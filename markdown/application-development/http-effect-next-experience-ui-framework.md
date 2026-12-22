---
title: Make HTTP requests
description: Use the createHttpEffect effect to make an HTTP request from a custom component and handle the response without managing the request internals.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/http-effect-next-experience-ui-framework.html
release: brazil
topic_type: task
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [createHttpEffect, HTTP requests, effects, Next Experience CLI]
breadcrumb: [Recipes, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Make HTTP requests

Use the createHttpEffect effect to make an HTTP request from a custom component and handle the response without managing the request internals.

## Before you begin

Role required: admin

## About this task

Sometimes you want your custom component to interact with the server. This operation involves making a request to the server and then using the response to update the component.

Use the `createHttpEffect` effect to make HTTP requests and consume the response without worrying about the internal implementation.

## Procedure

1.  Install the `@servicenow/ui-effect-http` package.

    ```
    npm install @servicenow/ui-effect-http -E
    ```

2.  Update `now-cli.json` to add the development proxy details and add `/api` to the list of proxies.

    ```
    // Ensure that your now-cli.json has the proxy details.
    // This will be available to you by default, if you use
    // @servicenow/cli to create component.
    
    "development": {
        "proxy": {
            "origin": "<your-instance-origin>",
            "proxies": ["/api"]
        }
    }
    ```

    **Note:** If your origin is not up and running, you see a `502` error.

3.  Install the `@servicenow/ui-effect-http` package by running the following command from your component root.

    ```
    npm install @servicenow/ui-effect-http -E
    ```

4.  Import `createHttpEffect` to create an effect.

    This example makes a `GET` call to get a list of users using the ServiceNow table API.

    ```
    import {createHttpEffect} from '@servicenow/ui-effect-http';
    
    // Get 10 users from the sys_user table
    const fetchUsers = createHttpEffect('/api/now/table/sys_user?sysparm_limit=10', {
        method: 'GET',
        successActionType: USER_FETCH_SUCCEEDED
    });
    
    actionHandlers: {
        [USER_FETCH_REQUESTED] : fetchUsers,
        [USER_FETCH_SUCCEEDED]: {
            effect: (coeffects) => {
                const {
                    action: {
                        payload
                    }
                } = coeffects;
    
                // Logging the result
                console.log(payload.result);
            }
        }
    }
    
    //Dispatch the action to fetch users
    dispatch(USER_FETCH_REQUESTED);
    ```

    The following example deletes a user from the `sys_user` table.

    ```
    const deleteUser = createHttpEffect('/api/now/table/sys_user/:id', {
        method: 'DELETE',
        pathParams: ['id'],
        successActionType: USER_DELETE_SUCCEEDED,
        errorActionType: USER_DELETE_FAILED
    });
    
    actionHandlers: {
        [USER_DELETE_REQUESTED]: deleteUser,
        [USER_DELETE_SUCCEEDED]: {
            // ...
        },
        [USER_DELETE_FAILED]: {
            // ...
        }
    }
    
    // The id param is passed via the dispatch payload
    dispatch(USER_DELETE_REQUESTED, {id : `02826bf03710200044e0bfc8bcbe5d76`});
    ```


