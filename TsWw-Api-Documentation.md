Welcome to the TsWwApi wiki
# Methods

## topGroups
Can be used to get top groups on TsWw Ordered by their point.
### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| offset | Integer | No | Default to 0 |
| limit | Integer | No | Default to 10 |
### Result
`GroupInfo`

## usersCount
Get registered users count in the connected group.
### Parameters
No Parameter.
### Result
`Integer`

## getUsers
Get users list in the connected group ordered by point. 
### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| offset | Integer | No | Default to 0 |
| limit | Integer | No | Default to 10 |
### Result
Array of `UserInfo`
 
## isUser
Check if a user is registered in connected group.
### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| userId | Integer | Yes | User telegram id |
### Result
`Boolean`

## getUser
Get information about a user in connected group.
### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| userId | Integer | Yes | User telegram id |
### Result
`UserInfo`

## myGroup
Get full information about connected group.
### Parameters
No parameters 
### Result
`GroupFullInfo`

## personalPoints
Get a list of users who have personal points in connected group ordered by point. 
### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| offset | Integer | No | Default to 0 |
| limit | Integer | No | Default to 10 |
### Result
Array of `UserInfo`

## getNames
Get saved name of users.
### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| userIds | Array of `Integer` | Yes | An array of users telegram id |
| htmlParse | `Boolean` | No | Pass true if you want to use names in html parsed case |
### Result
Dictionary of `Integer`, `String`

You can use [PyTasky](https://github.com/immmdreza/PyTasky) a package for TsWw Api in python 🐍 


Read more about basic methods [Here](https://taskyonline.com/docs.html)
