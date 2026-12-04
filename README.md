# 📘 Plataforma de Dades

Aquest repositori recopila diversos **exemples, guies i instructius** per treballar amb la **plataforma de dades implementada a Microsoft Fabric**, incloent la connexió al SQL Endpoint, integració amb Power BI i exemples de programació en Python per a l'accés autenticat.

---
## 🧭 Índex

1. [Guia d'inici](#1-guia-dinici)
   - [Primers passos](<1. Guia d'inici/1. Primers passos.md>)
   - [Espais de treball](<1. Guia d'inici/2. Espais de treball.md>)
   - [Catàleg capa gold](<1. Guia d'inici/3. Cataleg capa gold.md>)
2. [Integració per consultar dades](#2-integració-per-consultar-dades)
   - [Data Agent MCP](<2. Integració per consultar dades/exemples/data_agent_mcp>)
   - [Databricks](<2. Integració per consultar dades/exemples/databricks>)
   - [GraphQL](<2. Integració per consultar dades/exemples/graphql>)
   - [JDBC](<2. Integració per consultar dades/exemples/jdbc>)
   - [ODBC](<2. Integració per consultar dades/exemples/odbc>)
   - [Power BI](<2. Integració per consultar dades/exemples/powerbi>)
   - [SQL Server](<2. Integració per consultar dades/exemples/sqlserver>)
3. [Integració per pujar dades](#3-integració-per-pujar-dades)
   - [Zona landing](<3. Integració per pujar dades/zona_landing>)

---
## 📂 Estructura del repositori

```
plataforma_dades/
 └── microsoft-fabric/
      ├── README.md
      │
      ├── 1. Guia d'inici/
      │     ├── 1. Primers passos.md
      │     ├── 2. Espais de treball.md
      │     └── 3. Cataleg capa gold.md
      │
      ├── 2. Integració per consultar dades/
      │     └── exemples/
      │           ├── data_agent_mcp/
      │           ├── databricks/
      │           ├── graphql/
      │           ├── jdbc/
      │           ├── odbc/
      │           ├── powerbi/
      │           ├── sqlserver/
      │           └── msal4j-1.18.0.jar
      │
      └── 3. Integració per pujar dades/
            └── zona_landing/
```

---
## 📖 Contingut per secció

### 1. Guia d'inici
Documentació de partida per començar a treballar amb la plataforma.

| Document | Descripció |
|---|---|
| **1. Primers passos** | Accés i primers passos a la plataforma |
| **2. Espais de treball** | Organització dels espais de treball de Fabric |
| **3. Catàleg capa gold** | Catàleg de dades disponibles a la capa gold |

### 2. Integració per consultar dades
Exemples pràctics de connexió al SQL Endpoint i a la capa gold des de diferents eines i tecnologies.

| Carpeta | Descripció |
|---|---|
| `data_agent_mcp` | Consum de dades mitjançant Data Agent / MCP |
| `databricks` | Connexió des de Databricks |
| `graphql` | Accés via API GraphQL |
| `jdbc` | Connexió amb driver JDBC |
| `odbc` | Connexió amb driver ODBC |
| `powerbi` | Integració amb Power BI |
| `sqlserver` | Connexió amb clients SQL Server |
| `msal4j-1.18.0.jar` | Llibreria MSAL4J per a l'autenticació amb Microsoft Entra ID (exemples Java/JDBC) |

### 3. Integració per pujar dades
Instructius per carregar dades a la plataforma a través de la **zona landing**.

---
## 📌 Objectiu del repositori
Aquest repositori té com a finalitat:
- Proporcionar **exemples pràctics** per equips tècnics.
- Servir com a **base de coneixement** per projectes a Microsoft Fabric.
- Unificar bones pràctiques de connexió, consum i gestió de dades a la plataforma.