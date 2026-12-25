# Code Review

## Some personal thoughts

Ask some questions about the PR when we are reviewing the code:

- Finding and introducing the coding conventions and standard, so team could follow together (write some code style guide document for the team), (eg: Defined type `any` inside TypeScript codebase)

- Think from infrastructure level, is the code going to break agreed structure of existing codebase or would be harder to be maintained later on? (eg: Higher level maintainence of the existing codebase)

- Think about whether the code is going to break the related code logic — for example, if we add a try/catch block in one of the sub-functions called `trackingCheckout` (which is used for tracking checkout functionality as one of the observability functionalities) and that sub-function belongs to the checkout functionality. If we catch the error in this function, it will block the entire checkout functionality, meaning the user will not be able to finish the checkout process because the observability function failed. The observability sub-function failing should not block the checkout functionality, right?

- Is the code satisfy with the business requirements? Or is it just a technical solution? [Don't forget to check the JIRA/Linear/Task related ticket descriptions and understand the business requirements]

- Is the code improved the tech debts or bring more to the existing codebase? (Eg: hardcode, same logic duplicated, too large functionality file created and etc ...)

- When reading code, please ask ourselves a question: is this code easier to understand? (When I write code, does next Engineer easier to capture the code logics with effective comments?)

- Is the code is wrong? (eg: code logic is not able to achieve the expected result and etc ...)

- Check the `unhappy paths`: empty, null, duplicate, timeout, concurrent, and partially failed, ensure both positive & negative path has been covered when doing coding development ~

- Is the code exposed some secrets, volunerabilities etc ...? (`Security` considerations)

- Check rollout and rollback. Can old and new versions run together during the deployment? Are migrations `backward compatible`?

- Please be very careful for the small and straight changes (We definitely are needed to think borader or wider when reviewing the small changes, sometimes, small changes could cause bigger issues)

- Is the code easy to be tested? (Unit test, integration test, etc ...) [Break the unit tests !!]

- When giving feedbacks, try to be more specific, and give some examples with a polite tone

- When receiving feedbacks, try to be more polite and ask constructive questions based on comments if certain parts are not clear

- Divide approval for 3 stages:

  - 1st stage: Merge blocker - the code better not merged into the `main/master/develop` branch

  - 2nd stage: To discuss - for the code we are not sure about, need to dive more

  - 3rd stage: Minor - Nit, optional, not important

- Better to have peer review for the PR, so we can get more feedbacks from the team before merge (slow down the merge process, specially when reviewing the PRs which are quite essential or with previous tech debts, or bugfixes and so on)

- If the code is very important, we can try to set break points to check the code logic and the data flow (eg: use `debugger` statement in the code)

- Last but not least, lets always encourage team members in order to bring more positive energy to the team ~

## Focus on TypeScript / JavaScript

- Keep `strict: true`. Also consider `noUncheckedIndexedAccess`, which catches `arr[0]` being undefined.

- No `any`. Use `unknown` and narrow it.

- Validate external data at runtime. Types vanish at compile time, so `as User` checks nothing.

```ts
const user = (await res.json()) as User;       // bad
const user = UserSchema.parse(await res.json()); // good (e.g. Zod)
```

- Better use const instead of enum, reference [doc](https://www.typescriptlang.org/docs/handbook/enums.html#objects-vs-enums)

- Challenge every `as`, `!`, and `@ts-ignore`. Prefer narrowing or satisfies. If suppression is unavoidable, use `@ts-expect-error` with a reason.

- Use `??` for defaults, not `||`, when `0`, `""`, or `false` are valid. Use `===`.

- Handle every `union` case. Use a `never` check in `default`, so new variants cause compile errors.

## Focus on NodeJS

- Don't swallow errors. Handle them or rethrow with `new Error("...", { cause: err })`. Don't leak stack traces to clients.

- Protect secrets. Keep them out of code, logs, and error messages. Validate required env vars at startup.


Above are my code review thoughts (will keep updated based on daily working experience), welcome to give me more feedbacks ~ Thanks for reading ~
