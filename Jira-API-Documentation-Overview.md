<div><p>Atlassian Jira REST API Overview</p>

<p>1. All Issues</p>

<p>Endpoint: `GET /rest/api/2/search`</p>

<p>Description: This API to retrieve a list of issues that match specific JQL queries. For example, you can search for all open issues assigned to a particular user, all issues with a specific label, or issues created within a specific date range</p>

<p>Documentation: [All Issue API Documentation] <a href="(https:/docs.atlassian.com/software/jira/docs/api/REST/9.7.2/%23api/2/issue-editIssue)">(https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/#api/2/search-search)</a></p>

<p>Swagger URL:  (https://api-dev.firmencockpit.online/swagger-ui/index.html#/jira-controller/filterJiraTicket)<br></p>

<p>Request</p>

<p>QUERY PARAMETERS</p>

<table><colgroup><col><col><col></colgroup><tbody><tr><td><p>Parameter</p></td><td><p>Type</p></td><td><p>Description</p></td></tr>
<tr><td><p>jql  </p></td><td><p>string </p></td><td><p>a JQL query string<br><br>i.e: project in ("FCO", "HPBS") and issuetype = Epic and status = "To Do" and assignee = 60dc58fa7fcd820073d94368  ORDER BY priority ASC   </p>

<p>//  60dc58fa7fcd820073d94368 is assignee account Id</p>

<p><br>key=HPBS-1585<br>Search the task on key Basis</p>

<p>summary%20~%20"summary title"<br>Search the task on summary Title Basis<br><br></p></td></tr>
<tr><td><p>                startAt</p></td><td><p>int </p></td><td><p>the index of the first issue to return (0-based)</p></td></tr>
<tr><td><p>                maxResults </p></td><td><p>                int </p></td><td><p>the maximum number of issues to return (defaults to 50). The maximum allowable value is dictated by the Jira property 'jira.search.views.default.max'. If you specify a value that is higher than this number, your search results will be truncated.</p></td></tr>
<tr><td><p>               validateQuery</p></td><td><p>               Boolean<br>               Default: true</p></td><td><p>whether to validate the JQL query</p></td></tr>
<tr><td><p>fields </p></td><td><p>string </p></td><td><p>the list of fields to return for each issue. By default, all navigable fields are returned.</p></td></tr>
<tr><td><p>expand </p></td><td><p>string </p></td><td><p>A comma-separated list of the parameters to expand.</p></td></tr>
</tbody></table>

<p>Responses</p>

<p>STATUS 200: application/jsonReturns a JSON representation of the search results.</p>

<p>EXAMPLE<br>{</p>

<p>    "expand": "names,schema",</p>

<p>    "startAt": 0,</p>

<p>    "maxResults": 50,</p>

<p>    "total": 1,</p>

<p>    "issues": [</p>

<p>        {</p>

<p>            "expand": "",</p>

<p>            "id": "10001",</p>

<p>            "self": "http://www.example.com/jira/rest/api/2/issue/10001",</p>

<p>            "key": "HSP-1"</p>

<p>        }</p>

<p>    ]</p>

<p>}</p>

<p>2. get particular Issue</p>

<p>Endpoint: `GET /rest/api/2/issue/{issueIdOrKey}`</p>

<p>Description: Returns a full representation of the issue for the given issue key.</p>

<p>Documentation: [Edit Issue API Documentation]( <a href="#api/2/issue-getIssue">https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/#api/2/issue-getIssue</a>)</p>

<p>Swagger URL:  (https://api-dev.firmencockpit.online/swagger-ui/index.html#/jira-controller/getJiraTickets)</p>

<p>Request</p>

<p>QUERY PARAMETERS</p>

<table><colgroup><col><col><col></colgroup><tbody><tr><td><p>Parameter</p></td><td><p>Type</p></td><td><p>Description</p></td></tr>
<tr><td><p>fields  </p></td><td><p>string </p></td><td><p>the list of fields to return for the issue. By default, all fields are returned.</p></td></tr>
<tr><td><p>                 expand</p></td><td><p>string </p></td><td></td></tr>
<tr><td><p>                properties</p></td><td><p>                string </p></td><td><p>the list of properties to return for the issue. By default no properties are returned.</p></td></tr>
<tr><td><p>               updateHistory</p></td><td><p>               Boolean<br></p></td><td></td></tr>
</tbody></table>

<p>Responses</p>

<p>STATUS 200: application/jsonReturns a full representation of a Jira issue in JSON format.</p>

<p>EXAMPLE<br></p>

<p>{</p>

<p>    "expand": "renderedFields,names,schema,operations,editmeta,changelog,versionedRepresentations",</p>

<p>    "id": "10002",</p>

<p>    "self": "http://www.example.com/jira/rest/api/2/issue/10002",</p>

<p>    "key": "EX-1",</p>

<p>    "fields": {</p>

<p>        "watcher": {</p>

<p>            "self": "http://www.example.com/jira/rest/api/2/issue/EX-1/watchers",</p>

<p>            "isWatching": false,</p>

<p>            "watchCount": 1,</p>

<p>            "watchers": [</p>

<p>                {</p>

<p>                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",</p>

<p>                    "name": "fred",</p>

<p>                    "displayName": "Fred F. User",</p>

<p>                    "active": false</p>

<p>                }</p>

<p>            ]</p>

<p>        },</p>

<p>        "attachment": [</p>

<p>            {</p>

<p>                "self": "http://www.example.com/jira/rest/api/2.0/attachments/10000",</p>

<p>                "filename": "picture.jpg",</p>

<p>                "author": {</p>

<p>                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",</p>

<p>                    "key": "JIRAUSER10100",</p>

<p>                    "name": "fred",</p>

<p>                    "emailAddress": "fred@example.com",</p>

<p>                    "avatarUrls": {</p>

<p>                        "48x48": "http://www.example.com/jira/secure/useravatar?size=large&amp;ownerId=fred",</p>

<p>                        "24x24": "http://www.example.com/jira/secure/useravatar?size=small&amp;ownerId=fred",</p>

<p>                        "16x16": "http://www.example.com/jira/secure/useravatar?size=xsmall&amp;ownerId=fred",</p>

<p>                        "32x32": "http://www.example.com/jira/secure/useravatar?size=medium&amp;ownerId=fred"</p>

<p>                    },</p>

<p>                    "displayName": "Fred F. User",</p>

<p>                    "active": true,</p>

<p>                    "deleted": false,</p>

<p>                    "timeZone": "Australia/Sydney",</p>

<p>                    "locale": "en_AU"</p>

<p>                },</p>

<p>                "created": "2023-08-31T09:59:04.863+0000",</p>

<p>                "size": 23123,</p>

<p>                "mimeType": "image/jpeg",</p>

<p>                "content": "http://www.example.com/jira/attachments/10000",</p>

<p>                "thumbnail": "http://www.example.com/jira/secure/thumbnail/10000"</p>

<p>            }</p>

<p>        ],</p>

<p>        "sub-tasks": [</p>

<p>            {</p>

<p>                "id": "10000",</p>

<p>                "type": {</p>

<p>                    "id": "10000",</p>

<p>                    "name": "",</p>

<p>                    "inward": "Parent",</p>

<p>                    "outward": "Sub-task"</p>

<p>                },</p>

<p>                "outwardIssue": {</p>

<p>                    "id": "10003",</p>

<p>                    "key": "EX-2",</p>

<p>                    "self": "http://www.example.com/jira/rest/api/2/issue/EX-2",</p>

<p>                    "fields": {</p>

<p>                        "status": {</p>

<p>                            "iconUrl": "http://www.example.com/jira//images/icons/statuses/open.png",</p>

<p>                            "name": "Open"</p>

<p>                        }</p>

<p>                    }</p>

<p>                }</p>

<p>            }</p>

<p>        ],</p>

<p>        "description": "example bug report",</p>

<p>        "project": {</p>

<p>            "self": "http://www.example.com/jira/rest/api/2/project/EX",</p>

<p>            "id": "10000",</p>

<p>            "key": "EX",</p>

<p>            "name": "Example",</p>

<p>            "avatarUrls": {</p>

<p>                "48x48": "http://www.example.com/jira/secure/projectavatar?size=large&amp;pid=10000",</p>

<p>                "24x24": "http://www.example.com/jira/secure/projectavatar?size=small&amp;pid=10000",</p>

<p>                "16x16": "http://www.example.com/jira/secure/projectavatar?size=xsmall&amp;pid=10000",</p>

<p>                "32x32": "http://www.example.com/jira/secure/projectavatar?size=medium&amp;pid=10000"</p>

<p>            },</p>

<p>            "projectCategory": {</p>

<p>                "self": "http://www.example.com/jira/rest/api/2/projectCategory/10000",</p>

<p>                "id": "10000",</p>

<p>                "name": "FIRST",</p>

<p>                "description": "First Project Category"</p>

<p>            }</p>

<p>        },</p>

<p>        "comment": [</p>

<p>            {</p>

<p>                "self": "http://www.example.com/jira/rest/api/2/issue/10010/comment/10000",</p>

<p>                "id": "10000",</p>

<p>                "author": {</p>

<p>                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",</p>

<p>                    "name": "fred",</p>

<p>                    "displayName": "Fred F. User",</p>

<p>                    "active": false</p>

<p>                },</p>

<p>                "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Pellentesque eget venenatis elit. Duis eu justo eget augue iaculis fermentum. Sed semper quam laoreet nisi egestas at posuere augue semper.",</p>

<p>                "updateAuthor": {</p>

<p>                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",</p>

<p>                    "name": "fred",</p>

<p>                    "displayName": "Fred F. User",</p>

<p>                    "active": false</p>

<p>                },</p>

<p>                "created": "2023-08-31T09:59:04.835+0000",</p>

<p>                "updated": "2023-08-31T09:59:04.835+0000",</p>

<p>                "visibility": {</p>

<p>                    "type": "role",</p>

<p>                    "value": "Administrators"</p>

<p>                }</p>

<p>            }</p>

<p>        ],</p>

<p>        "issuelinks": [</p>

<p>            {</p>

<p>                "id": "10001",</p>

<p>                "type": {</p>

<p>                    "id": "10000",</p>

<p>                    "name": "Dependent",</p>

<p>                    "inward": "depends on",</p>

<p>                    "outward": "is depended by"</p>

<p>                },</p>

<p>                "outwardIssue": {</p>

<p>                    "id": "10004L",</p>

<p>                    "key": "PRJ-2",</p>

<p>                    "self": "http://www.example.com/jira/rest/api/2/issue/PRJ-2",</p>

<p>                    "fields": {</p>

<p>                        "status": {</p>

<p>                            "iconUrl": "http://www.example.com/jira//images/icons/statuses/open.png",</p>

<p>                            "name": "Open"</p>

<p>                        }</p>

<p>                    }</p>

<p>                }</p>

<p>            },</p>

<p>            {</p>

<p>                "id": "10002",</p>

<p>                "type": {</p>

<p>                    "id": "10000",</p>

<p>                    "name": "Dependent",</p>

<p>                    "inward": "depends on",</p>

<p>                    "outward": "is depended by"</p>

<p>                },</p>

<p>                "inwardIssue": {</p>

<p>                    "id": "10004",</p>

<p>                    "key": "PRJ-3",</p>

<p>                    "self": "http://www.example.com/jira/rest/api/2/issue/PRJ-3",</p>

<p>                    "fields": {</p>

<p>                        "status": {</p>

<p>                            "iconUrl": "http://www.example.com/jira//images/icons/statuses/open.png",</p>

<p>                            "name": "Open"</p>

<p>                        }</p>

<p>                    }</p>

<p>                }</p>

<p>            }</p>

<p>        ],</p>

<p>        "worklog": [</p>

<p>            {</p>

<p>                "self": "http://www.example.com/jira/rest/api/2/issue/10010/worklog/10000",</p>

<p>                "author": {</p>

<p>                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",</p>

<p>                    "name": "fred",</p>

<p>                    "displayName": "Fred F. User",</p>

<p>                    "active": false</p>

<p>                },</p>

<p>                "updateAuthor": {</p>

<p>                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",</p>

<p>                    "name": "fred",</p>

<p>                    "displayName": "Fred F. User",</p>

<p>                    "active": false</p>

<p>                },</p>

<p>                "comment": "I did some work here.",</p>

<p>                "updated": "2023-08-31T09:59:04.869+0000",</p>

<p>                "visibility": {</p>

<p>                    "type": "group",</p>

<p>                    "value": "jira-developers"</p>

<p>                },</p>

<p>                "started": "2023-08-31T09:59:04.869+0000",</p>

<p>                "timeSpent": "3h 20m",</p>

<p>                "timeSpentSeconds": 12000,</p>

<p>                "id": "100028",</p>

<p>                "issueId": "10002"</p>

<p>            }</p>

<p>        ],</p>

<p>        "updated": 1,</p>

<p>        "timetracking": {</p>

<p>            "originalEstimate": "10m",</p>

<p>            "remainingEstimate": "3m",</p>

<p>            "timeSpent": "6m",</p>

<p>            "originalEstimateSeconds": 600,</p>

<p>            "remainingEstimateSeconds": 200,</p>

<p>            "timeSpentSeconds": 400</p>

<p>        }</p>

<p>    },</p>

<p>    "names": {</p>

<p>        "watcher": "watcher",</p>

<p>        "attachment": "attachment",</p>

<p>        "sub-tasks": "sub-tasks",</p>

<p>        "description": "description",</p>

<p>        "project": "project",</p>

<p>        "comment": "comment",</p>

<p>        "issuelinks": "issuelinks",</p>

<p>        "worklog": "worklog",</p>

<p>        "updated": "updated",</p>

<p>        "timetracking": "timetracking"</p>

<p>    },</p>

<p>    "schema": {}</p>

<p>}</p>

<p>3. Create Issue</p>

<p>Endpoint: `POST /rest/api/2/issue`</p>

<p>Description: Creates an issue or a sub-task from a JSON representation.</p>

<p>Documentation: [Edit Issue API Documentation] <a href="#api/2/issue-createIssue)">( https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/#api/2/issue-createIssue)</a></p>

<p>Swagger URL:  (https://api-dev.firmencockpit.online/swagger-ui/index.html#/jira-ticket-controller/saveJiraTicket)</p>

<p>Request</p>

<p>QUERY PARAMETERS</p>

<table><colgroup><col><col><col></colgroup><tbody><tr><td><p>Parameter</p></td><td><p>Type</p></td><td><p>Description</p></td></tr>
<tr><td><p>updateHistory</p></td><td><p>              Boolean</p>

<p>             Default: true</p></td><td><p>if true then the user's project history is updated</p></td></tr>
</tbody></table>

<p>EXAMPLE</p>

<p>{</p>

<p>    "update": {</p>

<p>        "worklog": [</p>

<p>            {</p>

<p>                "add": {</p>

<p>                    "timeSpent": "60m",</p>

<p>                    "started": "2011-07-05T11:05:00.000+0000"</p>

<p>                }</p>

<p>            }</p>

<p>        ]</p>

<p>    },</p>

<p>    "fields": {</p>

<p>        "project": {</p>

<p>            "id": "10000"</p>

<p>        },</p>

<p>        "summary": "something's wrong",</p>

<p>        "issuetype": {</p>

<p>            "id": "10000"</p>

<p>        },</p>

<p>        "assignee": {</p>

<p>            "name": "homer"</p>

<p>        },</p>

<p>        "reporter": {</p>

<p>            "name": "smithers"</p>

<p>        },</p>

<p>        "priority": {</p>

<p>            "id": "20000"</p>

<p>        },</p>

<p>        "labels": [</p>

<p>            "bugfix",</p>

<p>            "blitz_test"</p>

<p>        ],</p>

<p>        "timetracking": {</p>

<p>            "originalEstimate": "10",</p>

<p>            "remainingEstimate": "5"</p>

<p>        },</p>

<p>        "security": {</p>

<p>            "id": "10000"</p>

<p>        },</p>

<p>        "versions": [</p>

<p>            {</p>

<p>                "id": "10000"</p>

<p>            }</p>

<p>        ],</p>

<p>        "environment": "environment",</p>

<p>        "description": "description",</p>

<p>        "duedate": "2011-03-11",</p>

<p>        "fixVersions": [</p>

<p>            {</p>

<p>                "id": "10001"</p>

<p>            }</p>

<p>        ],</p>

<p>        "components": [</p>

<p>            {</p>

<p>                "id": "10000"</p>

<p>            }</p>

<p>        ],</p>

<p>        "customfield_30000": [</p>

<p>            "10000",</p>

<p>            "10002"</p>

<p>        ],</p>

<p>        "customfield_80000": {</p>

<p>            "value": "red"</p>

<p>        },</p>

<p>        "customfield_20000": "06/Jul/11 3:25 PM",</p>

<p>        "customfield_40000": "this is a text field",</p>

<p>        "customfield_70000": [</p>

<p>            "jira-administrators",</p>

<p>            "jira-software-users"</p>

<p>        ],</p>

<p>        "customfield_60000": "jira-software-users",</p>

<p>        "customfield_50000": "this is a text area. big text.",</p>

<p>        "customfield_10000": "09/Jun/81"</p>

<p>    }</p>

<p>}</p>

<p>Responses</p>

<p>STATUS 201: Returned if it updated the issue successfully.<br>EXAMPLE</p>

<p>{</p>

<p>    "id": "10000",</p>

<p>    "key": "TST-24",</p>

<p>    "self": "http://www.example.com/jira/rest/api/2/issue/10000"</p>

<p>}</p>

<p>STATUS 400: Returned if the user doesn't have permissions to disable user's notification.</p>

<p>{</p>

<p>    "errorMessages": [],</p>

<p>    "errors": {</p>

<p>        "priority": "Could not find valid 'id' or 'name' in priority object."</p>

<p>    }</p>

<p>}</p>

<p>4. Edit Issue</p>

<p>Endpoint: `PUT /rest/api/2/issue/{issueIdOrKey}`</p>

<p>Description: This API allows you to edit an existing issue in Jira. You can modify various attributes of the issue, such as its summary, description, status, priority, and more. This endpoint supports updating the issue's fields.</p>

<p>Documentation: [Edit Issue API Documentation] <a href="(https:/docs.atlassian.com/software/jira/docs/api/REST/9.7.2/%23api/2/issue-editIssue)">(https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/#api/2/issue-editIssue)</a>   </p>

<p>Swagger URL:  (https://api-dev.firmencockpit.online/swagger-ui/index.html#/jira-controller/UpdataJiraTicket)<br> </p>

<p>Payload: For update priority</p>

<table><colgroup><col></colgroup><tbody><tr><td><p>{</p>

<p>  "fields": {</p>

<p>    "priority": {</p>

<p>      "id": "2"</p>

<p>    }</p>

<p>  }</p>

<p>}<br>// id will change according to priority</p></td></tr>
</tbody></table>

<p>UpdateSatatus: To update the status of an issue in Jira, you can follow these steps:</p>

<p>Fetch Available Transitions:</p>

<p>Use the GET /rest/api/2/issue/{issueIdOrKey}/transitions API endpoint to fetch the available transitions for the issue. This will give you a list of transition IDs that you can use to update the status.</p>

<p>GET /rest/api/2/issue/{issueIdOrKey}/transitions</p>

<p>This will return a JSON response with information about available transitions and their IDs.</p>

<p>Choose the Desired Transition:</p>

<p>From the list of available transitions, identify the one that corresponds to the status transition you want to perform. Note down its id.</p>

<p>Update Status:</p>

<p>Use the POST /rest/api/2/issue/{issueIdOrKey}/transitions API endpoint to update the status of the issue. Pass the chosen transition ID in the JSON payload as you mentioned:</p>

<table><colgroup><col></colgroup><tbody><tr><td><p>{</p>

<p>  "transition": {</p>

<p>    "id": "chosen_transition_id"</p>

<p>  }</p>

<p>}</p>

<p>//Replace "chosen_transition_id" with the actual transition ID you want to use.</p>

<p>//POST /rest/api/2/issue/{issueIdOrKey}/transitions</p>

<p>//This will perform the transition and update the status of the issue according to the chosen transition.</p></td></tr>
</tbody></table>

<p><br></p>

<p>Request</p>

<p>QUERY PARAMETERS</p>

<table><colgroup><col><col><col></colgroup><tbody><tr><td><p>Parameter</p></td><td><p>Type</p></td><td><p>Description</p></td></tr>
<tr><td><p>notifyUsers </p></td><td><p>              Boolean</p>

<p>             Default: true</p></td><td><p>Send the email with notification that the issue was updated to users that watch it. Admin or project admin permissions are required to disable the notification.</p></td></tr>
</tbody></table>

<p>EXAMPLE</p>

<p>{"update":{"summary":[{"set":"Bug in business logic"}],"components":[{"set":""}],"timetracking":[{"edit":{"originalEstimate":"1w 1d","remainingEstimate":"4d"}}],"labels":[{"add":"triaged"},{"remove":"blocker"}]},"fields":{"summary":"This is a shorthand for a set operation on the summary field","customfield_10010":1,"customfield_10000":"This is a shorthand for a set operation on a text custom field"},"historyMetadata":{"type":"myplugin:type","description":"text description","descriptionKey":"plugin.changereason.i18.key","activityDescription":"text description","activityDescriptionKey":"plugin.activity.i18.key","actor":{"id":"tony","displayName":"Tony","type":"mysystem-user","avatarUrl":"http://mysystem/avatar/tony.jpg","url":"http://mysystem/users/tony"},"generator":{"id":"mysystem-1","type":"mysystem-application"},"cause":{"id":"myevent","type":"mysystem-event"},"extraData":{"keyvalue":"extra data","goes":"here"}},"properties":[{"key":"key1","value":'properties' : 'can be set at issue create or update time'},{"key":"key2","value":'and' : 'there can be multiple properties'}]}<br><br>Responses</p>

<p>STATUS 400: Returned if the requested issue update failed.</p>

<p>STATUS 204: Returned if it updated the issue successfully.</p>

<p>STATUS 403: Returned if the user doesn't have permissions to disable user's notification.</p>

<p>5. Get all statuses</p>

<p>Endpoint: `GET /rest/api/2/project/{projectIdOrKey}/statuses`</p>

<p>Description: This API retrieves a list of all issue statuses available in Jira. You can use this information to understand the possible statuses an issue can have. Statuses are important for workflow management in Jira.</p>

<p>Documentation: [Get Status API Documentation] <a href="https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/%23api/2/project-getAllStatuses">(https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/#api/2/project-getAllStatuses)</a><br><br>Swagger URL:  (https://api-dev.firmencockpit.online/swagger-ui/index.html#/jira-controller/getStatuses)</p>

<p>Responses</p>

<p>STATUS 200 - application/jsonReturned if the project exists and the user has permission to view its components. Contains a full representation of issue types with status values which are valid for each issue type.</p>

<p>EXAMPLE</p>

<p>[</p>

<p>    {</p>

<p>        "self": "http://localhost:8090/jira/rest/api/2.0/issueType/3",</p>

<p>        "id": "3",</p>

<p>        "name": "Task",</p>

<p>        "subtask": false,</p>

<p>        "statuses": [</p>

<p>            {</p>

<p>                "self": "http://localhost:8090/jira/rest/api/2.0/status/10000",</p>

<p>                "description": "The issue is currently being worked on.",</p>

<p>                "iconUrl": "http://localhost:8090/jira/images/icons/progress.gif",</p>

<p>                "name": "In Progress",</p>

<p>                "id": "10000"</p>

<p>            },</p>

<p>            {</p>

<p>                "self": "http://localhost:8090/jira/rest/api/2.0/status/5",</p>

<p>                "description": "The issue is closed.",</p>

<p>                "iconUrl": "http://localhost:8090/jira/images/icons/closed.gif",</p>

<p>                "name": "Closed",</p>

<p>                "id": "5"</p>

<p>            }</p>

<p>        ]</p>

<p>    }</p>

<p>]</p>

<p> 6. Get priorities</p>

<p>Endpoint: `GET /rest/api/2/priority`</p>

<p>Description: This API retrieves a list of all issue priorities defined in Jira. Priorities help in classifying the importance or urgency of issues. You can use this endpoint to fetch the available priority levels.</p>

<p>Documentation: [Get Priority API Documentation] (<a href="https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/%23api/2/priority-getPriorities">https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/#api/2/priority-getPriorities</a>)</p>

<p><br>Swagger URL:  (https://api-dev.firmencockpit.online/swagger-ui/index.html#/jira-controller/getAllPriority)</p>

<p>Responses</p>

<p>STATUS 200 - application/jsonReturned if the priorities exists and the user has permission to view it. Contains a full representation of the priority in JSON format.</p>

<p>EXAMPLE</p>

<p>[</p>

<p>    {</p>

<p>        "self": "http://www.example.com/jira/rest/api/2/priority/3",</p>

<p>        "statusColor": "#009900",</p>

<p>        "description": "Major loss of function.",</p>

<p>        "iconUrl": "http://www.example.com/jira/images/icons/priorities/major.png",</p>

<p>        "name": "Major"</p>

<p>    },</p>

<p>    {</p>

<p>        "self": "http://www.example.com/jira/rest/api/2/priority/5",</p>

<p>        "statusColor": "#cfcfcf",</p>

<p>        "description": "Very little impact.",</p>

<p>        "iconUrl": "http://www.example.com/jira/images/icons/priorities/trivial.png",</p>

<p>        "name": "Trivial"</p>

<p>    }</p>

<p>]</p>

<p>7. Find bulk assignable users</p>

<p>Endpoint: `GET /rest/api/2/user/assignable/multiProjectSearch`</p>

<p>Description: This API allows you to search for users who are assignable to issues in multiple projects. You can specify search criteria to filter users based on various attributes.</p>

<p>Documentation: [User Assignable Multi-Project Search API Documentation] (<a href="https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/%23api/2/user-findBulkAssignableUsers">https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/#api/2/user-findBulkAssignableUsers</a>)</p>

<p>Swagger URL:  (https://api-dev.firmencockpit.online/swagger-ui/index.html#/jira-controller/getAllUser)</p>

<p>Request</p>

<p>QUERY PARAMETERS</p>

<table><colgroup><col><col><col></colgroup><tbody><tr><td><p>Parameter</p></td><td><p>Type</p></td><td><p>Description</p></td></tr>
<tr><td><p>username</p></td><td><p>              string</p></td><td><p>the username</p></td></tr>
<tr><td><p>       projectKeys</p></td><td><p>       string</p></td><td><p>the keys of the projects we are finding assignable users for, comma-separated</p></td></tr>
<tr><td><p>maxResults</p></td><td><p>int</p></td><td><p>Default: 50</p></td></tr>
</tbody></table>

<p>Responses</p>

<p>STATUS 200 - application/jsonReturns a full representation of a Jira user in JSON format.</p>

<p>EXAMPLE</p>

<p>[</p>

<p>    {</p>

<p>        "self": "http://www.example.com/jira/rest/api/2/user?username=fred",</p>

<p>        "key": "JIRAUSER10100",</p>

<p>        "name": "fred",</p>

<p>        "emailAddress": "fred@example.com",</p>

<p>        "avatarUrls": {</p>

<p>            "48x48": "http://www.example.com/jira/secure/useravatar?size=large&amp;ownerId=fred",</p>

<p>            "24x24": "http://www.example.com/jira/secure/useravatar?size=small&amp;ownerId=fred",</p>

<p>            "16x16": "http://www.example.com/jira/secure/useravatar?size=xsmall&amp;ownerId=fred",</p>

<p>            "32x32": "http://www.example.com/jira/secure/useravatar?size=medium&amp;ownerId=fred"</p>

<p>        },</p>

<p>        "displayName": "Fred F. User",</p>

<p>        "active": true,</p>

<p>        "deleted": false,</p>

<p>        "timeZone": "Australia/Sydney",</p>

<p>        "locale": "en_AU"</p>

<p>    },</p>

<p>    {</p>

<p>        "self": "http://www.example.com/jira/rest/api/2/user?username=andrew",</p>

<p>        "key": "JIRAUSER10200",</p>

<p>        "name": "andrew",</p>

<p>        "emailAddress": "andrew@example.com",</p>

<p>        "avatarUrls": {</p>

<p>            "48x48": "http://www.example.com/jira/secure/useravatar?size=large&amp;ownerId=andrew",</p>

<p>            "24x24": "http://www.example.com/jira/secure/useravatar?size=small&amp;ownerId=andrew",</p>

<p>            "16x16": "http://www.example.com/jira/secure/useravatar?size=xsmall&amp;ownerId=andrew",</p>

<p>            "32x32": "http://www.example.com/jira/secure/useravatar?size=medium&amp;ownerId=andrew"</p>

<p>        },</p>

<p>        "displayName": "Andrew Anderson",</p>

<p>        "active": false,</p>

<p>        "deleted": false,</p>

<p>        "timeZone": "Europe/Warsaw",</p>

<p>        "locale": "en_UK"</p>

<p>    }</p>

<p>]</p>

<p> 8. Get All Projects</p>

<p>Endpoint: ` GET /rest/api/2/project `</p>

<p>Description: This API retrieves a list of all projects in your Jira instance. Projects are used to organize work and issues. You can obtain project details such as project keys, names, and descriptions.</p>

<p>Documentation: [Get All Projects API Documentation] (<a href="https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/%23api/2/project-getAllProjects">https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/#api/2/project-getAllProjects</a>)<br><br>Swagger URL:  (https://api-dev.firmencockpit.online/swagger-ui/index.html#/jira-controller/getAllProject)</p>

<p>Request</p>

<p>QUERY PARAMETERS</p>

<table><colgroup><col><col><col></colgroup><tbody><tr><td><p>Parameter</p></td><td><p>Type</p></td><td><p>Description</p></td></tr>
<tr><td><p>expand</p></td><td><p>              string</p></td><td><p>the parameters to expand</p></td></tr>
<tr><td><p>       recent</p></td><td><p>       int</p></td><td><p>if this parameter is set then only projects recently accessed by the current user (if not logged in then based on HTTP session) will be returned (maximum count limited to the specified number but no more than 20).</p></td></tr>
<tr><td><p>includeArchived</p></td><td><p>boolean</p></td><td><p>whether to include archived projects in response, default: false</p></td></tr>
<tr><td><p>browseArchive</p></td><td><p>boolean</p></td><td><p>whether to include only projects where current user can browse archive</p></td></tr>
</tbody></table>

<p>Responses</p>

<p>STATUS 200 - application/jsonReturns a list of projects for which the user has the BROWSE, ADMINISTER or PROJECT_ADMIN project permission.</p>

<p>EXAMPLE</p>

<p>[</p>

<p>    {</p>

<p>        "self": "http://www.example.com/jira/rest/api/2/project/EX",</p>

<p>        "id": "10000",</p>

<p>        "key": "EX",</p>

<p>        "name": "Example",</p>

<p>        "avatarUrls": {</p>

<p>            "48x48": "http://www.example.com/jira/secure/projectavatar?size=large&amp;pid=10000",</p>

<p>            "24x24": "http://www.example.com/jira/secure/projectavatar?size=small&amp;pid=10000",</p>

<p>            "16x16": "http://www.example.com/jira/secure/projectavatar?size=xsmall&amp;pid=10000",</p>

<p>            "32x32": "http://www.example.com/jira/secure/projectavatar?size=medium&amp;pid=10000"</p>

<p>        },</p>

<p>        "projectCategory": {</p>

<p>            "self": "http://www.example.com/jira/rest/api/2/projectCategory/10000",</p>

<p>            "id": "10000",</p>

<p>            "name": "FIRST",</p>

<p>            "description": "First Project Category"</p>

<p>        }</p>

<p>    },</p>

<p>    {</p>

<p>        "self": "http://www.example.com/jira/rest/api/2/project/ABC",</p>

<p>        "id": "10001",</p>

<p>        "key": "ABC",</p>

<p>        "name": "Alphabetical",</p>

<p>        "avatarUrls": {</p>

<p>            "48x48": "http://www.example.com/jira/secure/projectavatar?size=large&amp;pid=10001",</p>

<p>            "24x24": "http://www.example.com/jira/secure/projectavatar?size=small&amp;pid=10001",</p>

<p>            "16x16": "http://www.example.com/jira/secure/projectavatar?size=xsmall&amp;pid=10001",</p>

<p>            "32x32": "http://www.example.com/jira/secure/projectavatar?size=medium&amp;pid=10001"</p>

<p>        },</p>

<p>        "projectCategory": {</p>

<p>            "self": "http://www.example.com/jira/rest/api/2/projectCategory/10000",</p>

<p>            "id": "10000",</p>

<p>            "name": "FIRST",</p>

<p>            "description": "First Project Category"</p>

<p>        }</p>

<p>    }</p>

<p>] </p>

<p>9. Get Issue All Types</p>

<p>Endpoint: ` GET /rest/api/2/issuetype `</p>

<p>Description: This API retrieves a list of all issue types defined in Jira. Issue types classify the nature of issues (e.g., bug, task, story). You can use this endpoint to get information about available issue types.</p>

<p>Documentation: [Get Issue All Types API Documentation] (<a href="https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/%23api/2/issuetype-getIssueAllTypes">https://docs.atlassian.com/software/jira/docs/api/REST/9.7.2/#api/2/issuetype-getIssueAllTypes</a>)<br><br>Swagger URL:  (https://api-dev.firmencockpit.online/swagger-ui/index.html#/jira-controller/getAllIssueType)</p>

<p>Responses</p>

<p>STATUS 200 - application/jsonReturned if the issue type exists and is visible by the calling user.</p>

<p>EXAMPLE</p>

<p>[</p>

<p>    {</p>

<p>        "self": "http://localhost:8090/jira/rest/api/2.0/issueType/3",</p>

<p>        "id": "3",</p>

<p>        "description": "A task that needs to be done.",</p>

<p>        "iconUrl": "http://localhost:8090/jira/images/icons/issuetypes/task.png",</p>

<p>        "name": "Task",</p>

<p>        "subtask": false,</p>

<p>        "avatarId": 1</p>

<p>    },</p>

<p>    {</p>

<p>        "self": "http://localhost:8090/jira/rest/api/2.0/issueType/1",</p>

<p>        "id": "1",</p>

<p>        "description": "A problem with the software.",</p>

<p>        "iconUrl": "http://localhost:8090/jira/images/icons/issuetypes/bug.png",</p>

<p>        "name": "Bug",</p>

<p>        "subtask": false,</p>

<p>        "avatarId": 10002</p>

<p>    }</p>

<p>]</p>

<p> 10. Jira API Access Token</p>

<p>External Documentation: [Jira API Access Token]</p>

<p>(<a href="https://github.com/habeko/portal-backend/wiki/Jira-Api-Access-Token">https://github.com/habeko/portal-backend/wiki/Jira-Api-Access-Token</a>)</p>

<p>Description: This external documentation provides information on how to obtain an access token for Jira's REST API. Access tokens are often required for authentication and authorization when making requests to Jira's API endpoints.</p>

</div>