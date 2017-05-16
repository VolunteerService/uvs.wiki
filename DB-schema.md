User:
* userPriviledge {manager || user || volunteer || admin}
* id
* login
* password (hash bcrypt)

В реальной базе к таблице надо будет обращаться по имени public.User (так так User зарезервированное имя в postgres)

Session:
* token
* userId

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





