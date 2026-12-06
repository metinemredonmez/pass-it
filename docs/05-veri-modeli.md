# 05 · Ana tablolar

| Tablo | Önemli alanlar | Not |
|---|---|---|
| users | `id, email, name, locale, timezone, settings` | Kimlik; şifresiz giriş + OAuth |
| workspaces / memberships | `workspace_id, user_id, role` | Kişisel alan da bir workspace |
| actors | `id, workspace_id, kind (human \| agent), user_id?, agent_id?` | Atama ve etkinlik hep actor üzerinden |
| areas / projects / sections | `name, color, view_prefs, order_key, archived_at` | order_key kesirli indeks |
| tasks | `title, notes, status, priority, start_at, due_at, rrule, assignee_id, delegate_id, parent_id, custom` | status: todo, agent_working, blocked, needs_review, done, cancelled |
| labels / task_labels | `name, color` |  |
| comments / attachments | `task_id, actor_id, body, file_key` | Agent çıktıları da yorum olarak düşer |
| reminders | `task_id, fire_at, channel, location?` |  |
| filters | `name, query` | Kayıtlı filtre sorguları |
| agents | `name, instructions, model, tool_policy, budget, schedule` | Yerleşik ve özel |
| agent_runs | `agent_id, task_id, status, steps, cost_usd, started_at, ended_at` |  |
| run_events | `run_id, seq, type, tool, input, output` | Canlı akış ve denetim izi |
| approvals | `run_id, tool, preview, status, decided_by` | Onay kuyruğu |
| notifications / deliveries | `user_id, type, payload, channel, state` | Kanal bazlı teslim durumu |
| integrations / oauth_tokens | `provider, scopes, encrypted_token` | Uygulama katmanında şifreli |
| api_keys / webhooks | `hash, scopes, url, secret` |  |
| changes | `workspace_id, seq, entity, entity_id, op, patch, actor_id` | Senkron ve etkinlik günlüğü |
| audit_log | `actor, action, target, ip, ua` | Admin eylemleri, değiştirilemez |
| plans / subscriptions / usage | `plan, period, agent_credits_used` | Kota ve faturalama |

