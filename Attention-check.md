## Description

This function is used to count the number of blurs and to end the experiment if the user has left the tab too often. If you want to use this function, you have to define a global variable with the name `varSystem.nBlur` and `varSystem.MAX_BLUR`.

## Parameters
1. **blur**: An object that has to include variables of `START_COUNT`, `MAX_BLUR` and `nBlur`.
2. **alert**: A boolean value. If it is true, a warning message will be displayed when participants leave the window. The default value is true.
3. **jsPsych**: The jsPsych object that you are using to run your experiment.

## How to use it

If you are using the jsPsych template, this function is involved in the `jsp.ts` file. You can change the `MAX_BLUR` parameter in the `setting.ts` file.

``` typescript
// Global variables for the system. Normally, you don't need to change them.
export const varSystem = {
  TRACK: false, // a switch to track participants' interactions with the browser
  nBLUR: 0, // use to count how many times participants left the browser
  MAX_BLUR: 3, // the maximum number of times participants can leave the browser
  LOOP: true, // a switch to control whether participants need to read the instruction and practice again
  FAILED_ATTENTION_CHECK: false,
};

```

If you are using other template, this function should be used when you initialise jsPsych.

```typescript
// Initialize JsPsych
export let jsPsych = initJsPsych({
  // check whether participants leave the window or not during the experiment
  on_interaction_data_update: function () {
    const instance = jsPsych;
    trackInteractions(varSystem, true, instance);
  },
})
```

