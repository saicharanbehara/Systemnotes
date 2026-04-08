## Module: Offline Chatbot

### Description
The Offline Chatbot module provides an always-accessible conversational assistant embedded within the system via a global floating interface. It enables asynchronous interaction without interrupting the host application. The module supports contextual conversations enhanced with user-provided documents, configurable interaction parameters, and session persistence. It also includes capabilities for exporting chat data and generating structured reports aligned with DLRL specifications.

---

### Tabular Representation

| Attribute | Description |
| :--- | :--- |
| **Actor** | User |
| **Trigger** | User clicks on the global floating chatbot icon |
| **Input** | User queries, uploaded documents, reference notes, configuration parameters (context size, tone, model settings) |
| **Flow of Events** | 1. Floating icon is available system-wide.<br>2. User clicks icon → mini pop-up opens asynchronously.<br>3. User can initiate chat / upload documents / expand window.<br>4. On expand → full workspace loads with chat history panel.<br>5. User interacts with chatbot using inputs and optional documents.<br>6. System processes input using configured parameters.<br>7. Response is generated and displayed.<br>8. User may adjust chat-level or general settings.<br>9. User can export chat or generate DLRL report. |
| **Basic Flow** | User opens chatbot → enters query → optionally uploads documents → system processes context → chatbot returns response → session stored in history |
| **Alternative Flow** | 1. User only views past chat history without new interaction.<br>2. User modifies settings before initiating chat.<br>3. User uploads documents without immediate query.<br>4. User maximizes directly without interacting in mini view.<br>5. Report generation fails due to insufficient data → system prompts user. |
| **Output** | Chat responses, updated chat history, exported chat files, DLRL formatted reports |
| **Pre-Condition** | Application is running; chatbot service is initialized; user has access permissions |
| **Post-Condition** | Chat session is stored; configurations applied; outputs (responses/export/report) generated successfully |

## Module: Database

### 1. Description
The **Database** module provides comprehensive capabilities for data visualization, management, and administrative control. It enables users to explore datasets through dynamic filtering and visualization tools such as maps and multi-dimensional plots. Additionally, it supports secure data operations including import, export, backup, and controlled deletion. 

The module enforces **role-based access control (RBAC)**, allowing privileged users to modify data and delegate authority when required.

---

### 2. Tabular Representation

| Attribute | Description |
| :--- | :--- |
| **Actor** | User, Admin, Approver |
| **Trigger** | User navigates to Database module |
| **Input** | Selected database, filter criteria, visualization parameters (2D/3D), import files, export criteria, authentication credentials |
| **Flow of Events** | 1. User enters module → dropdown displays available databases.<br>2. User selects database → dataset is loaded.<br>3. User applies filters to refine dataset.<br>4. User selects visualization type (Map / 2D / 3D plot).<br>5. System renders visualization based on selected parameters.<br>6. User customizes visible columns.<br>7. Admin/Approver may update data fields.<br>8. User performs operations: Load, Backup, Export, Authorization, or Self-Destruction.<br>9. System validates inputs and permissions.<br>10. Operation executed with logs/feedback generated. |
| **Basic Flow** | User selects database → views dataset → applies filters → visualizes data → optionally performs operations (export/import/backup) |
| **Alternative Flow** | 1. **No database selected:** system remains idle.<br>2. **Invalid filters:** no data displayed.<br>3. **Unauthorized access:** Access denied if unauthorized user attempts admin action.<br>4. **Import failure:** Error log generated.<br>5. **Backup failure:** Retry prompt shown.<br>6. **Self-destruction:** Requires dual authentication; if not satisfied, action aborted.<br>7. **Authorization transfer failure:** Failed due to invalid credentials. |
| **Output** | Filtered dataset view, map visualization, 2D/3D plots, updated database records, exported files, backup confirmation, error logs |
| **Pre-Condition** | Database is available; user is authenticated; appropriate role permissions assigned |
| **Post-Condition** | Data viewed/modified/exported; logs generated; backup created or database deleted (if authorized); access control updated (if transferred) |