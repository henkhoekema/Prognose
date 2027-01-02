# Energiekosten voorspellen

Hiermee kun je de verwachte jaarlijkse energiekosten van een individueel apparaat berekenen. We gebruiken hiervoor het gemeten energieverbruik van het afgelopen uur, de afgelopen dag of de afgelopen week.

Je kiest zelf welke meetperiode als uitgangspunt wordt gebruikt. De prognose wordt vervolgens automatisch omgerekend naar een verwacht jaarverbruik en de bijbehorende jaarlijkse elektriciteitskosten.

## Hoe werkt het?

Een smart plug meet het actuele vermogen van een apparaat in Watt (W). Met behulp van de Riemann sum Integral-integratie wordt dit vermogen omgerekend naar energieverbruik in kilowattuur (kWh).

Vervolgens bepalen drie statistische sensoren het energieverbruik over verschillende perioden:

- Afgelopen uur
- Afgelopen 24 uur
- Afgelopen 7 dagen

Met een keuzelijst selecteer je de gewenste prognosebasis. Home Assistant extrapoleert het gemeten verbruik naar een heel jaar en berekent de verwachte kosten op basis van het ingestelde elektriciteitstarief.

In dit voorbeeld gebruiken we de volgende vermogenssensor:

`sensor.smart_plug_afwasmachine_vermogen`

## Integratiesensor

De integratiesensor berekent het energieverbruik op basis van het gemeten vermogen.

```yaml
sensor:
  - platform: integration
    source: sensor.smart_plug_afwasmachine_vermogen
    name: Energie afwasmachine
    unique_id: energie_afwasmachine
    unit_prefix: k
    unit_time: h
    method: trapezoidal
    round: 3
    max_sub_interval:
      minutes: 1
```

De aangemaakte sensor is:

`sensor.energie_afwasmachine`

Deze sensor telt het energieverbruik vanaf het moment van activering op.

## Statistische sensoren

Met deze drie sensoren wordt het verbruik over verschillende perioden bepaald.

```yaml
sensor:
  - platform: statistics
    name: Afwasmachine verbruik 1 uur
    unique_id: afwasmachine_verbruik_1_uur
    entity_id: sensor.energie_afwasmachine
    state_characteristic: change
    max_age:
      hours: 1
    sampling_size: 1000

  - platform: statistics
    name: Afwasmachine verbruik 1 dag
    unique_id: afwasmachine_verbruik_1_dag
    entity_id: sensor.energie_afwasmachine
    state_characteristic: change
    max_age:
      days: 1
    sampling_size: 1000

  - platform: statistics
    name: Afwasmachine verbruik 1 week
    unique_id: afwasmachine_verbruik_1_week
    entity_id: sensor.energie_afwasmachine
    state_characteristic: change
    max_age:
      days: 7
    sampling_size: 1000
```

De drie statistische sensoren leveren het verbruik over het afgelopen uur, de afgelopen 24 uur en de afgelopen 7 dagen.

## Helpers

Maak twee helpers aan via Instellingen → Apparaten en diensten → Helpers.

### Helper 1 – Elektriciteitsprijs

Entiteit:
`input_number.elektriciteitsprijs`

| Instelling | Waarde |
|---|---|
| Eenheid | €/kWh |
| Minimum | 0 |
| Maximum | 2 |
| Stapgrootte | 0,001 |



### Helper 2 – Prognosebasis

Entiteit:
`input_select.prognosebasis_afwasmachine`

| Instelling | Waarde |
|---|---|
| Opties | Uur, Dag, Week |

Met deze keuzelijst bepaal je welke meetperiode wordt gebruikt voor de jaarlijkse prognose.

## Templatesensoren

Er worden twee templatesensoren aangemaakt.
De eerste berekent het verwachte jaarlijkse energieverbruik in kWh.
De tweede berekent de verwachte jaarlijkse elektriciteitskosten in euro's.

```yaml
template:
  - sensor:
      - name: "Prognose jaarlijks verbruik afwasmachine"
        unique_id: prognose_jaarlijks_verbruik_afwasmachine
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: measurement
        icon: mdi:chart-line
        state: >
          {% set basis = states('input_select.prognosebasis_afwasmachine') | lower %}
          {% if basis == 'uur' %}
            {{ (states('sensor.afwasmachine_verbruik_1_uur') | float(0) * 8760) | round(2) }}
          {% elif basis == 'dag' %}
            {{ (states('sensor.afwasmachine_verbruik_1_dag') | float(0) * 365) | round(2) }}
          {% elif basis == 'week' %}
            {{ (states('sensor.afwasmachine_verbruik_1_week') | float(0) * 52) | round(2) }}
          {% else %}
            0
          {% endif %}

      - name: "Prognose jaarlijkse kosten afwasmachine"
        unique_id: prognose_jaarlijkse_kosten_afwasmachine
        unit_of_measurement: "€"
        icon: mdi:currency-eur
        state: >
          {{
            (
              states('sensor.prognose_jaarlijks_verbruik_afwasmachine') | float(0)
              *
              states('input_number.elektriciteitsprijs') | float(0)
            ) | round(2)
          }}
```

### Hoe wordt de prognose berekend?

| Prognosebasis | Berekening |
|---|---|
| Uur | Verbruik × 8760 uren |
| Dag | Verbruik × 365 dagen |
| Week | Verbruik × 52 weken|

Het jaarlijkse energieverbruik wordt vervolgens vermenigvuldigd met de ingestelde elektriciteitsprijs.

**Voorbeeld:**

Bij een weekverbruik van 3,2 kWh en een elektriciteitsprijs van € 0,28 per kWh:

- Jaarverbruik: 3,2 × 52 = 166,4 kWh
- Jaarlijkse kosten: 166,4 × € 0,28 = € 46,59

## Dashboardkaart

Voeg onderstaande kaart toe aan het dashboard.

```yaml
type: entities
title: Jaarprognose afwasmachine
show_header_toggle: false
entities:
  - entity: input_number.elektriciteitsprijs
    name: Elektriciteitsprijs per kWh
  - entity: input_select.prognosebasis_afwasmachine
    name: Prognose op basis van
  - type: divider
  - entity: sensor.afwasmachine_verbruik_1_uur
    name: Verbruik afgelopen uur
  - entity: sensor.afwasmachine_verbruik_1_dag
    name: Verbruik afgelopen dag
  - entity: sensor.afwasmachine_verbruik_1_week
    name: Verbruik afgelopen week
  - type: divider
  - entity: sensor.prognose_jaarlijks_verbruik_afwasmachine
    name: Verwacht jaarverbruik
  - entity: sensor.prognose_jaarlijkse_kosten_afwasmachine
    name: Verwachte jaarkosten
```

**Belangrijk:** de statistische meetperioden moeten eerst voldoende meetgegevens verzamelen. Vooral de weekmeting heeft tijd nodig om een volledige meetperiode op te bouwen.

---

## Toepassingen:

- Wasmachine
- Vaatwasser
- Quooker
- Droger
- Koelkast

Per apparaat zijn een eigen vermogenssensor, integratiesensor, statistische sensoren en bijbehorende helpers nodig.
De berekeningsmethode blijft hetzelfde.

## Licentie

Dit project is beschikbaar onder de Creative Commons
Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

Je mag dit project gratis gebruiken, kopiëren, aanpassen en delen,
mits je Henk Hoekema als oorspronkelijke maker vermeldt.

Commercieel gebruik is niet toegestaan zonder voorafgaande
schriftelijke toestemming.

Licentievoorwaarden:
https://creativecommons.org/licenses/by-nc/4.0/
