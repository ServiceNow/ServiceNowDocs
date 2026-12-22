---
title: Avoid render
description: Set the nowAvoidRender property to instruct the framework to skip a view re-render when a deep state update results in an equivalent value.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/avoid-render-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 3
keywords: [nowAvoidRender, declarative operations, vDOM, updateState]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Avoid render

Set the **nowAvoidRender** property to instruct the framework to skip a view re-render when a deep state update results in an equivalent value.

**nowAvoidRender** is a component property that tells the framework not to re-render the view when updating a shallow or deeply nested part of state results in the same state. When you set **nowAvoidRender**, the framework detects that the state hasn't changed at any depth and skips virtual DOM processing and the view re-render for that update.

## Example

This component opts in to **nowAvoidRender** and exercises it against the declarative `SET`, `ASSIGN`, and `MERGE` update-state operations. It also covers literal \(non-declarative\) state updates at both a primitive and a non-primitive depth.

```
import {createCustomElement, declarativeOperations} from '@servicenow/ui-core';

let viewCalled = 0;
const view = (state, helpers) => {
    const {dispatch} = helpers;
    viewCalled += 1;
    return (
        <div>
            <p>Total views called - {viewCalled}</p>
            <p>Declarative update state test</p>
            <p>set deep primitive - {state.setOperation.level1.level2.primitive}</p>
            <button id="SET_OPERATION_PRIMITVE" on-click={() => dispatch('SET_OPERATION_PRIMITVE')}>
                set operation deep object primitive test
            </button>
            <br></br>
            <p>set deep non primitive - {state.setOperation.level1.level2.nonPrimitive.foo}</p>
            <button
                id="SET_OPERATION_NON_PRIMITVE"
                on-click={() => dispatch('SET_OPERATION_NON_PRIMITVE')}
            >
                set operation deep object non-primitive test
            </button>
            <br></br>
            <p>assign deep primitive - {state.assignOperation.level1.level2.primitive}</p>
            <button id="ASSIGN_OPERATION_PRIMITVE" on-click={() => dispatch('ASSIGN_OPERATION_PRIMITVE')}>
                assign operation deep object primitive test
            </button>
            <br></br>
            <p>assign deep non primitive - {state.assignOperation.level1.level2.nonPrimitive.foo}</p>
            <button
                id="ASSIGN_OPERATION_NON_PRIMITIVE"
                on-click={() => dispatch('ASSIGN_OPERATION_NON_PRIMITIVE')}
            >
                assign operation deep object non-primitive test
            </button>
            <br></br>
            <p>merge deep primitive - {state.mergeOperation.level1.level2.primitive}</p>
            <button id="MERGE_OPERATION_PRIMITVE" on-click={() => dispatch('MERGE_OPERATION_PRIMITVE')}>
                merge operation deep object primitive test
            </button>
            <br></br>
            <p>merge deep non-primitive - {state.mergeOperation.level1.level2.nonPrimitive.foo}</p>
            <button
                id="MERGE_OPERATION_NON_PRIMITVE"
                on-click={() => dispatch('MERGE_OPERATION_NON_PRIMITVE')}
            >
                merge operation deep object non-primitive test
            </button>
            <br></br>
            <p>Non Declarative update state test</p>
            <p>literal deep primitive - {state.literalUpdate.level1.level2.primitive}</p>
            <button id="LITERAL_PRIMITIVE_TEST" on-click={() => dispatch('LITERAL_PRIMITIVE_TEST')}>
                literal deep object primitive test
            </button>
            <br></br>
            <p>
                literal deep object deep primitive - {state.literalUpdate.level1.level2.nonPrimitive.foo}
            </p>
            <button
                id="LITERAL_NON_PRIMITIVE_TEST"
                on-click={() => dispatch('LITERAL_NON_PRIMITIVE_TEST')}
            >
                literal deep object non-primitive test
            </button>
            <p>literal deep array operation - {state.literalUpdate.level1.level2.array[1]}</p>
            <button id="LITERAL_ARRAY_TEST" on-click={() => dispatch('LITERAL_ARRAY_TEST')}>
                literal deep array test
            </button>
        </div>
    );
};

createCustomElement('operation-example', {
    view,
    properties: {
        nowAvoidRender: {
            default: true
        }
    },
    initialState: {
        setOperation: {
            level1: {
                level2: {
                    primitive: 1,
                    nonPrimitive: {
                        foo: 'iam from set operation'
                    }
                }
            }
        },
        assignOperation: {
            level1: {
                level2: {
                    primitive: 1,
                    nonPrimitive: {
                        foo: 'iam from assign operation',
                        bar: {test: 1}
                    }
                }
            }
        },
        mergeOperation: {
            level1: {
                level2: {
                    primitive: 1,
                    nonPrimitive: {
                        foo: 'iam from merge operation'
                    }
                }
            }
        },
        literalUpdate: {
            level1: {
                level2: {
                    primitive: 1,
                    nonPrimitive: {
                        foo: 'iam from literal update'
                    },
                    array: [1, 2, 3]
                }
            }
        }
    },
    actionHandlers: {
        SET_OPERATION_PRIMITVE({updateState}) {
            updateState({
                path: 'setOperation.level1.level2.primitive',
                value: 1,
                operation: declarativeOperations.SET
            });
        },
        SET_OPERATION_NON_PRIMITVE({updateState}) {
            updateState({
                path: 'setOperation.level1.level2.nonPrimitive',
                value: {foo: 'iam from set operation'},
                operation: declarativeOperations.SET
            });
        },
        ASSIGN_OPERATION_PRIMITVE({updateState}) {
            updateState({
                path: 'assignOperation.level1.level2.primitive',
                value: 1,
                operation: declarativeOperations.ASSIGN
            });
        },
        ASSIGN_OPERATION_NON_PRIMITIVE({updateState}) {
            updateState({
                path: 'assignOperation.level1.level2.nonPrimitive',
                value: {bar: {test: 1}},
                operation: declarativeOperations.ASSIGN
            });
        },
        MERGE_OPERATION_PRIMITVE({updateState}) {
            updateState({
                path: 'mergeOperation.level1.level2.primitive',
                value: 1,
                operation: declarativeOperations.MERGE
            });
        },
        MERGE_OPERATION_NON_PRIMITVE({updateState}) {
            updateState({
                path: 'mergeOperation.level1.level2.nonPrimitive',
                value: {foo: 'iam from merge operation'},
                operation: declarativeOperations.MERGE
            });
        },
        LITERAL_PRIMITIVE_TEST({updateState}) {
            updateState({
                literalUpdate: {
                    level1: {
                        level2: {
                            primitive: 1,
                            nonPrimitive: {
                                foo: 'iam from literal update'
                            },
                            array: [1, 2, 3]
                        }
                    }
                }
            });
        },
        LITERAL_NON_PRIMITIVE_TEST({updateState}) {
            updateState({
                literalUpdate: {
                    level1: {
                        level2: {
                            primitive: 1,
                            nonPrimitive: {
                                foo: 'iam from literal update'
                            },
                            array: [1, 2, 3]
                        }
                    }
                }
            });
        },
        LITERAL_ARRAY_TEST({updateState}) {
            updateState({
                literalUpdate: {
                    level1: {
                        level2: {
                            primitive: 1,
                            nonPrimitive: {
                                foo: 'iam from literal update'
                            },
                            array: [1, 2, 3]
                        }
                    }
                }
            });
        }
    }
});
```

**Note:**

**nowAvoidRender** doesn't apply to declarative array update operations, such as `push`, `pop`, `shift`, `unshift`, `splice`, and `concat`.

The default value of **nowAvoidRender** is `false`. The framework applies this optimization only when a component explicitly opts in by setting the property.

