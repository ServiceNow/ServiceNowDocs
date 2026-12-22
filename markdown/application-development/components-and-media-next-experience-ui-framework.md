---
title: Adding media to a component
description: Add images or video that are stored on a ServiceNow instance to your component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/components-and-media-next-experience-ui-framework.html
release: brazil
topic_type: task
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [media, images, video, now-cli.json, proxy]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Adding media to a component

Add images or video that are stored on a ServiceNow instance to your component.

## Before you begin

Role required: admin

## About this task

Your component can reference images or video stored on a ServiceNow instance.

## Procedure

1.  Upload your image to your ServiceNow instance.

    If the image is not already uploaded, upload it from **System UI** &gt; **Images**.

2.  Configure your `now-cli.json` file so that you can see the image in your component within your development environment.

    1.  Add the ServiceNow instance that contains your uploaded image to `development.proxy.origin`.

    2.  Set `development.proxy.headers.Authorization` to the base64-encoded username:password for that instance.

    3.  Add `"/*.png"` to `development.proxy.proxies[]`, assuming the uploaded image extension is `.png`.

    ```
    {
    	"development": {
    		"proxy": {
    			"origin": "https://myinstance.service-now.com",
    			"proxies": ["/*.png"]
    		}
    	}
    }
    ```

3.  Add an `<img>` tag to your component view.

    Set the `src` attribute to `{image-name}.{extension}`, for example `my-background.png`.

4.  Confirm that the image is reachable at the root of your configured instance.

    For example, if you uploaded `my-background.png` to `some-instance.service-now.com`, the image is reachable at `https://some-instance.service-now.com/my-background.png`. Your `img` tag's `src` attribute points to `my-background.png`.

5.  Run your component locally with `now-cli develop --open`.

    Your image appears in the running component.

6.  Verify your component source matches the expected structure.

    The following example assumes that `snow-logo.png` was uploaded to the instance configured in your `now-cli.json` file.

    ```
    import {createCustomElement} from '@servicenow/ui-core';
    import snabbdom from '@servicenow/ui-renderer-snabbdom';
    import styles from './styles.scss';
    const imgSrc = 'snow-logo.png';
    const view = () => {
    	return <img src={imgSrc} />;
    };
    
    createCustomElement('hello-background', {
    	renderer: {type: snabbdom},
    	view,
    	styles
    });
    ```

7.  Add a video that has been uploaded to your ServiceNow instance.

    1.  Upload your video to **System UI** &gt; **Videos**.

    2.  Add the appropriate video format to `development.proxy.proxies[]` in your `now-cli.json` file.

    3.  Add a video tag to your component source code.


