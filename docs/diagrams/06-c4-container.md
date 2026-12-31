# 06 — C4 Container

life-roles-skills-api เป็นบริการเดี่ยวหนึ่งเรื่อง (Roles and skills) มีฐานข้อมูลของตัวเอง โค้ดร่วมมาจาก `platform-cellkit` 2.0.2 ที่ล็อกรุ่นไว้ repo นี้ไม่มีโค้ด API กลางของตัวเอง ถือ `cell.yaml`, migrations, ไฟล์สำหรับปล่อยงาน ขั้นตอนธุรกิจอยู่ใน [01](01-business-process.md)

อ่านจาก commit `f1d9c00285` เมื่อ 2026-12-31

```mermaid
flowchart TB
  CALLER["ผู้เรียก: เว็บ, MCP, งานอัตโนมัติ (ถือ token ของตัวเอง)"]
  subgraph RW["Railway project life-roles-skills-api (Docker image เดียว)"]
    API["roles-skills-api: FastAPI, healthcheck /health, หลับเมื่อไม่มีคนใช้"]
    PUB["roles-skills-publisher: roles-skills-publish, cron 5 * * * * UTC, จบแล้วปิด"]
  end
  subgraph LOCAL["เครื่องของเจ้าของ"]
    MCP["roles-skills-mcp: stdio"]
    DBT["roles-skills-db: migrate, provision"]
  end
  DB[("Neon Postgres: 12 ตารางข้อมูล, outbox, RLS ต่อ workspace")]
  EP["empire-platform: สิทธิ์ การบันทึกการทำงาน audit"]
  CALLER -->|HTTPS, Bearer JWT| API
  MCP -->|HTTPS, token ของผู้เรียก| API
  API -->|role roles_skills_api| DB
  API -->|decide ก่อนอ่าน, execution รอบการเขียน| EP
  DBT -->|role roles_skills_migrator| DB
  API -->|graph events ทันทีหลังเขียน เมื่อมี publisher token| EP
  PUB -->|role roles_skills_publisher| DB
  PUB -->|graph events ที่ค้าง| EP
```

## ส่วนประกอบ

| ส่วน | รันที่ไหน | ทำอะไร |
|---|---|---|
| `roles-skills-api` | Railway | API ของทุกทรัพยากรด้านล่าง ตรวจ JWT เอง แล้วถามสิทธิ์ที่ empire-platform |
| `roles-skills-publisher` | Railway cron `5 * * * *` UTC | ส่ง event ใน outbox ที่ยังไม่ถึงปลายทาง เฉพาะ workspace ของ publisher token |
| `roles-skills-mcp` | เครื่องที่เปิด MCP | เครื่องมือ `roles-skills.<resource>.*` เรียก API ด้วย token ของผู้เรียก |
| `roles-skills-db` | เครื่องของเจ้าของ | สร้างฐานข้อมูลและรัน migration ไม่ได้รันเองตอนปล่อย |

## ข้อมูล

| ทรัพยากร | เส้นทาง | ตาราง | ส่ง event |
|---|---|---|---|
| personal-role | `/v1/personal-roles` | `personal_roles` | ใช่ |
| personal-role-context-link | `/v1/personal-role-context-links` | `personal_role_context_links` | ไม่ |
| personal-role-goal-link | `/v1/personal-role-goal-links` | `personal_role_goal_links` | ไม่ |
| personal-role-project-link | `/v1/personal-role-project-links` | `personal_role_project_links` | ไม่ |
| personal-role-task-link | `/v1/personal-role-task-links` | `personal_role_task_links` | ไม่ |
| role-goal-link | `/v1/role-goal-links` | `role_goal_links` | ไม่ |
| skill-category | `/v1/skill-categories` | `skill_categories` | ไม่ |
| skill | `/v1/skills` | `skills` | ใช่ |
| role-path-step | `/v1/role-path-steps` | `role_path_steps` | ไม่ |
| role-project-allocation | `/v1/role-project-allocations` | `role_project_allocations` | ไม่ |
| role-skill-link | `/v1/role-skill-links` | `role_skill_links` | ไม่ |
| progress-entry | `/v1/progress-log` | `progress_log` | ใช่ |

ความสัมพันธ์ในฐานข้อมูลเดียวกัน (foreign key):

```mermaid
erDiagram
  personal_role ||--o{ personal_role_context_link : "personal_role_id"
  personal_role ||--o{ personal_role_goal_link : "personal_role_id"
  personal_role ||--o{ personal_role_project_link : "personal_role_id"
  personal_role ||--o{ personal_role_task_link : "personal_role_id"
  skill_category ||--o{ skill_category : "parent_id"
  skill_category ||--o{ skill : "category_id"
  skill ||--o{ role_path_step : "skill_id"
  skill ||--o{ role_skill_link : "skill_id"
  skill ||--o{ progress_entry : "skill_id"
```

ช่องที่เก็บ id ไว้เฉย ๆ ไม่มีใครตรวจว่ามีจริง: `personal-role-context-link.context_id`, `personal-role-goal-link.goal_id`, `personal-role-project-link.project_id`, `personal-role-task-link.task_id`, `role-goal-link.role_id`, `role-goal-link.goal_id`, `role-path-step.role_id`, `role-project-allocation.role_id`, `role-project-allocation.project_id`, `role-project-allocation.goal_id`, `role-skill-link.role_id`

## เมื่อบางส่วนล่ม

| ล่ม | ผล |
|---|---|
| empire-platform | อ่านและเขียนไม่ได้ (503) ตั้งใจให้เป็นแบบนี้ เพราะไม่รู้สิทธิ์ก็ไม่ให้ผ่าน `/health` ยังตอบปกติ |
| ฐานข้อมูล Neon | อ่านและเขียนไม่ได้ `/health` ยังตอบปกติ เพราะบอกแค่ว่าโปรแกรมเปิดอยู่ `platform-cellkit` 2.0.2 ยังไม่มี `/readyz` ที่ตรวจฐานข้อมูล |
| เฉพาะส่วนรับ event ของ empire-platform | การเขียนสำเร็จตามปกติ event ค้างใน outbox แล้วส่งใหม่ในรอบถัดไป เฉพาะ workspace ของ publisher token |

## ปล่อยและย้อนกลับ

รวมเข้า `main` แล้ว Railway ปล่อยเองหลัง CI ผ่าน ทุกบริการอยู่ Singapore ใกล้ฐานข้อมูล ย้อนกลับด้วยการ redeploy รุ่นก่อนใน Railway ส่วน migration เพิ่มไฟล์ใหม่ต่อท้ายเท่านั้น จึงไม่ย้อนตามโค้ด

Sources: `cell.yaml`, `pyproject.toml`, `.railway/railway.ts`, `Dockerfile`, `db/roles.sql`, `migrations/`; `platform-cellkit` 2.0.2: `app.py`, `platform.py`, `db.py`, `publisher.py`
