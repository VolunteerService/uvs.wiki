User:
* userPriviledge {manager || user || volunteer || admin}
* id
* login
* password (hash bcrypt)

Session:
* token
* userId

UserTag:
* userId
* tag

Event:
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





