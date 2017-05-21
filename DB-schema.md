User:
* userPriviledge {manager || user || volunteer || admin}
* id
* login
* password (hash bcrypt)

В реальной базе к таблице надо будет обращаться по имени public.User (так так User зарезервированное имя в postgres)

Session:
Используется в качестве Storage для express-session, код генерации этой таблицы взят из модуля connect-pg-simple, который является Store для express-session.

UserTag:
* userId
* tag

Event:
* id
* fblink
* pointsCost
* pointsRevenue
* managerId
* volunteersQuota
* volunteersRevenueQuota

EventTicket:
* userId
* eventId
* participantType {cost || revenue}

EventTags:
* eventId
* tag

Project:
* id
* name
* description
* managerId

ProjectMember:
* projectId
* userId

ProjectTags:
* projectId
* tag

DonateTransaction:
* userId
* amount
* timestamp

MonthlyBudget:
* year
* month
* budget





