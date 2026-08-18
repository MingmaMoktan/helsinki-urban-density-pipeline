# helsinki-urban-density-pipeline
End-to-end data engineering pipeline built with Python, PostGIS, and Docker. Ingests, models, and visualizes historical HSY/HRI building and population grid data for the Helsinki Metropolitan Region to track urban density evolution.
graph TD
    subgraph Data Sources
        A1[HSY Building Grid Data] --> B[Docker Ingestion & Python Pipeline]
        A2[HRI Population Grid Data] --> B
    end

    subgraph Storage Layer
        B -->|Geopandas / SQLAlchemy| C[(PostgreSQL + PostGIS)]
    end

    subgraph Presentation Layer
        C --> D[Streamlit Dashboard & Interactive Map]
    end

    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#bbf,stroke:#333,stroke-width:2px
