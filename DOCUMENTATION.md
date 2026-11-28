# Documentation — choix de modélisation

## Modèle de données (gold)

```mermaid
erDiagram
    fact_booking }o--|| dim_flight : "flight_id"
    fact_booking }o--|| dim_passenger : "passenger_id"
    fact_booking }o--|| dim_airport : "airport_id (départ)"
    fact_booking }o--|| dim_currency : "currency"
    dim_flight }o--|| dim_airport : "origin / destination"

    fact_booking {
        varchar booking_id PK
        varchar passenger_id FK
        varchar flight_id FK
        varchar airport_id FK
        varchar currency FK
        varchar seat_class
        varchar booking_channel
        date booking_date
        decimal amount
        decimal amount_eur "calculé : amount x rate_to_eur"
        timestamp insert_timestamp
        timestamp update_timestamp
    }
    dim_flight {
        varchar flight_id PK
        varchar flight_number
        varchar airline
        varchar origin_airport_id FK
        varchar destination_airport_id FK
        date flight_date
        time departure_time
        time arrival_time
        varchar aircraft_type
        int duration_minutes "calculé"
        boolean arrives_next_day "calculé"
        boolean is_active
        date deleted_date
        timestamp insert_timestamp
        timestamp update_timestamp
    }
    dim_passenger {
        varchar passenger_id PK
        varchar first_name
        varchar last_name
        varchar gender "Male / Female"
        varchar nationality
        varchar email
        date birth_date
        date signup_date
        varchar source_system "en / fr"
        int age "calculé"
        varchar age_range "calculé"
        boolean is_active
        date deleted_date
        timestamp insert_timestamp
        timestamp update_timestamp
    }
    dim_airport {
        varchar airport_id PK
        varchar iata_code
        varchar airport_name
        varchar city
        varchar country
        boolean is_active
        date deleted_date
        timestamp insert_timestamp
        timestamp update_timestamp
    }
    dim_currency {
        varchar currency PK
        double rate_to_eur
    }
```

`agg_revenue_daily_airline` agrège le chiffre d'affaires (EUR) par `booking_date` × `airline`.

## Fait et dimensions

- **Fait : `fact_booking`**, une ligne par réservation. C'est un évènement daté et immuable, avec une mesure additive (`amount`). La source ne livre que les nouveautés du jour.
- **Dimensions : vols, passagers, aéroports** (plus `dim_currency`, fournie). Ils décrivent le contexte d'une réservation, évoluent dans le temps et sont livrés en export complet chaque jour. Les passagers EN et FR sont fusionnés en un seul schéma (colonnes renommées, genre et dates normalisés, origine dans `source_system`).
- **Attributs calculés** : durée de vol (+ 24 h si l'arrivée est avant le départ), âge et tranche d'âge au 30/09/2025 (date fixe, pour un résultat reproductible), `amount_eur`.

## Mises à jour et suppressions

- **Réservations** : insert simple (`ON CONFLICT DO NOTHING`), rejouable sans doublon.
- **Dimensions** : upsert. Une ligne absente de l'export du jour n'est jamais effacée : elle passe en `is_active = false` avec une `deleted_date`, ce qui préserve les références des réservations. Si elle réapparaît, elle est réactivée.
- **Gold** : reconstruit entièrement à partir du silver à chaque passage.

## Limites connues

- Pas d'historique (SCD1) : une correction écrase l'ancienne valeur.
- Durées calculées sur des heures sans fuseau horaire : ce n'est pas forcément le temps de vol réel.
- L'âge n'est pas celui au moment de la réservation.
- Les réservations sur des vols désactivés (774) restent dans le chiffre d'affaires.
- Taux de change fixes.
- Un export tronqué désactiverait à tort les lignes absentes.
- La reconstruction complète du gold ne passerait pas à grande échelle.
- Le contrôle d'intégrité signale les anomalies sans les bloquer.
- `update_timestamp` change à chaque chargement pour les aéroports (code fourni), mais seulement lors d'un vrai changement pour les vols et les passagers.

## Exécution

`python ingestion/run_month.py` charge l'init puis les 30 jours de septembre.
