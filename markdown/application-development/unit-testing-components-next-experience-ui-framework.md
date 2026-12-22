---
title: General guidelines for unit testing components
description: Follow these general guidelines to unit-test Next Experience UI Framework component views and effects with Jest.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/unit-testing-components-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [unit testing, UI Framework, Jest, mocking, effects]
breadcrumb: [General guidelines, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# General guidelines for unit testing components

Follow these general guidelines to unit-test Next Experience UI Framework component views and effects with Jest.

## Unit-testing best practices

Unit-testing a UI Framework component as a whole is not always possible or practical. Test the component's views, effects, and related functions instead.

Writing a good unit test matters more than the specific testing technologies you use. If you're unsure what makes a good unit test, start from any general unit-testing guide. Test-driven development \(TDD\) is one possible starting point, but it is not the only approach.

## Use Jest

Jest is the default unit-testing framework in Next Experience CLI. Use it to unit-test UI Framework component views, effects, and related functions.

## Mock component imports

Jest lets you mock imports in the modules and files you're testing. Mock any UI Framework component that a view under test imports. Jest uses JSDOM to simulate a browser-like environment, and JSDOM does not support custom elements, so you must mock UI Framework component imports.

Mocking a component import is also useful when you snapshot-test a view: the markup that another custom component generates isn't relevant to a view snapshot test, which only needs to confirm that the view itself generated the expected markup.

For example, if a view imports `now-icon`, mock it as follows.

```
jest.mock('@servicenow/now-icon', () => {});
```

You can mock any import and return a mock API from it. Use spies to mock methods, and confirm that each spy is called with the expected arguments.

## Unit-test views

Snapshot-test views using Jest.

## Unit-test effects

An effect is a function, so you test it the same way: by mocking its arguments. The following example assumes the effect `myEffect` calls `dispatch(SOMETHING_HAPPENED, {foo: 1})`.

```
import {SOMETHING_HAPPENED} from '../constants';
import myEffect from '../myEffect';
import sinon from 'sinon';
import chai from 'chai';
import sinonChai from 'sinon-chai';

chai.use(sinonChai);

describe('myEffect', () => {
    it(`should dispatch the ${SOMETHING_HAPPENED} action`, () => {
        const dispatch = sinon.spy();
        const coeffects = {dispatch, action: {payload: {foo: 1}}};

        myEffect(coeffects);

        expect(dispatch).to.have.been.calledOnce;
        expect(dispatch.calledWith(SOMETHING_HAPPENED, {foo: 1})).to.be.true;
    });
});
```

