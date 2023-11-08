If e.g. the `on_finish` function of an `HtmlKeyboardResponsePlugin` trial is annotated like this:

```typescript
on_finish: (data: HtmlKeyboardResponseTrialData) => {
      console.log(data.rt);
      console.log(data.abc);
    },

```

The second `console.log` line would be red underlined in the editor since the compiler can now check whether this attribute actually exists in the generated data.