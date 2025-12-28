# Availability Management

The main purpose of availability management practice is to ensure that services deliver the agreed levels of availability to meet the needs of customers and users. The availability management practice ensures that requirements for availability of services and resources are understood and fulfilled with organization's strategy. 

## Availability

The ability of an IT service or other configuration item is to perform its agreed functions when needed. 

Availability is simple to measure and understand; it depends on how frequently service fails, and how quickly it recovers after a failure. **MTBF** and **MTRS**  are used for this kind of tasks
**MTBF** > Mean Time Between Failures
MTRS > Mean Time to Restore Services

## Vital Business Function (VBF)

Vital Business Function (VBF) is a term used to reflect a part of service that is crucial to organization's success. For example, an email service's VBF would be to send and receive emails, not to open calendars

## Availability Criteria

- the criticality of business functions that are enabled by the service
- thresholds for various forms of underperformance and unavailability; for example, delay in sending or receiving mails may be treated as service degradation, not service unavailability, until they reach the agreed threshold
- the number of users, business units, and sites that are impacted; for example a service may be considered as unavailable if more than certain percentage of users are affected
- the number of vital users, business units, and sites that are impacted; in case of an email service, employees work in customer support are able to use email service, but internal interns are not able to, then email service is considered as available
- the service delivery schedule and peak hours: a service that only has outages at night or on weekends may not be considered as unavailable

# Service Continuity Management

The purpose of Service Continuity Management practice is to ensure that the availability and performance of a service are maintained at sufficient levels in the case of disaster. 

## Disaster

A sudden unplanned event that causes great damage or serious loss to an organization. 

## Service Continuity

The capability of the service provider to continue service operations at predefined acceptable levels following a disaster

To successfully recover from a disaster, a service provider should define the service continuity requirements. They include:
- **Recovery Time Object (RTO)**
- **Recovery Point Object (RPO)**
- **Minimum Target Service Level**

## RTO

This represents maximum amount of agreed time within which a product or an activity must be resumed, resources must be recovered. For example, if RTO is 2 hours, it means system should be back within 2 hours following a disaster
- Service Level Agreement fines

## RPO

The maximum amount of data, measured in time, that organization can tolerate to lose. In other words, it measures time between data backups. For example, if RPO is 15 minutes, it means system can tolerate no more than 15 minutes of data from last backup
- criticality of the data

## Minimum target service level

The level of service which is acceptable a service provider to achieve its objectives during a disruption. The minimum target service level is usually defined in forms of:
- list of specific service actions and functionalities that should be available to users
- limited number of users who should have access to service 
- limited number of transactions that users should be able to process during a disruption

## Business Impact Analysis

A key activity in the service continuity management practice that detects Vital Business Functions (VBFs) and their dependencies. These dependencies may include suppliers, people, IT services and so on. BIA defines recovery requirements of IT services. These requirements include, RTOs, RPOs, Minimum target service levels for each IT service. 

- identifying dependencies and supporting resources for these activities
- prioritizing timeframes for resuming activities at minimum acceptable level
- assessing the impacts over time of not performing
- identifying activities that support the provision of products and services

## Service Continuity/Disaster recovery plans

**Service Continuity Plans** a set of clearly defined plans related to how an organization will recover from a disaster and return to pre-disaster condition, considering four dimensions of service management. Service Continuity plans guide the service provider when responding, recovering, and restoring a service to normal levels of disruption. 

## Service Continuity Plans

**Response plan** - this defines how the service provider initially reacts to disruptive event in order to prevent damage
**Recovery plan** - this defines how the service provider recovers the service in order to achieve RTOs and RPOs
**Plan of returning to normal operations** - this defines how the service provider resumes normal operations following recovery 

Note: give examples for each of them in the exam

## Business Continuity Plans

**Emergency response** - to interact with all emergency services and activities
**Evacuation response** - to ensure safety of personnel
**Crisis management and public relations plan** - plans for control of different crises and management of media and public relations
**Security plan** - showing how all aspect of security are managed in normal and recovery sites
**Communication plan** - showing how all aspect of communication will be handled and managed

| Availability Management               | Service Continuity Management     |
| ------------------------------------- | --------------------------------- |
| Focus on high-probability risk        | Focus on high-impact risks        |
| More proactive                        | More reactiva                     |
| MTBF, MTRS                            | RTO, RPO                          |
| Reduces likelihood of unwanted events | Reduces impact of unwanted events |
| Business as usual                     | Exceptional circumstances         |
