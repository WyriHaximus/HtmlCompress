# Instruction Economy (check before `every` instruction you add)

Before adding an instruction `anywhere` (`AGENTS.md`s, rules, agents, skills, hooks, configs): prefer the `native` mechanism (frontmatter field, config key, existing rule, a router to the single source) over new prose, and prefer `deleting` prose over adding it. Every added instruction is a contradiction-and-drift surface; condensed copies of another artifact's content create undetected drift. Success metric: the diff shrinks or holds while capability grows. Consistency beats token thrift.

Before doing anything read this file to ensure you are up to date with it.

# Project Instructions

## Dependencies
- Install: `make install`.
- Require a new package: `make composer-require "PACKAGENAME"` or `make composer-require "PACKAGENAME --dev"`.

## Executing commands
- Do now use `cd` for everything, you're already in the root!
- Check `make help` for all available commands.
- Check `make help-contrib` for all available contrib commands.
- Need something custom that is not in the list? Use `make run "YOUR COMMAND HERE"` to run a command in the container and run whatever you require there.
- If a package needs custom `make` commands, put them in `etc/Makefile`, then run `make install` to make them available through the root `Makefile`.
- Always split tasks up in small chunks and feed those to sub agents, then collect what comes out of that, make logical groups for the next set of tasks to be split over subagents.
- When using shell commands like `rm`, `mv`, or `cp` for repo paths, invoke them through `make run` so they use the container.
- When making `API` calls prefer using `MCP` tools over `cURL`.

## Flow
- Always check `AGENTS.md` when starting on a task.
- After each logical block of changes made ensure `make contrib` passes.
- Before you return to the uses run `make` to ensure all QA checks pass.
- Use `make unit-testing-filter TESTCLASSNAME_OR_TESTMETHODNAME` to run a specific test, and `make mutation-testing-filter PATH [PATH…]` to mutation test specific source and/or test files.
- Always add unit tests for new code.
- If `composer.lock` is out of sync with `composer.json`, run `make update`.

## Writing code
- Keep implementations clear; after adding a feature, review it for improvements. Less code is more.
- Make sure the code is readable and clear.
- Prefer a logical block of code to be within one screen size over splitting it up into smaller functions.
- Make a class static if it doesn't hold state.
- Put classes in logical folders.
- Review written code for clarity, maintainability, testability, and duplication.
- Search existing code for examples of established patterns.
- Search existing code for classes/methods you can use instead of writing your own.

## Markdown
- Always use Markdown in comments to improve readability
- When referring to code/files/lines/commits, always link to them
- Always put class names/file names/line numbers/commit SHAs in backticks
- Always link every reference that has a URL (`[label](url)`); never bare backticks or plain text alone
- Composer packages → GitHub repo (resolve via Packagist); docs and specs → canonical URL
- When wrapping license text (MIT or any other license), disable Vale rules with inline comments: `<!-- vale write-good = NO -->` and `<!-- vale proselint.CurlyQuotes = NO -->` before the permission paragraph, `<!-- vale neighbor.AllCapsProse = NO -->` before the uppercase disclaimer, and re-enable in reverse order (`<!-- vale neighbor.AllCapsProse = yes -->`, `<!-- vale write-good = yes -->`, `<!-- vale proselint.CurlyQuotes = yes -->`) after

## Unit tests
- Test the happy flows (PHPUnit)
- Test the unhappy flows (PHPUnit)
- Test the edge cases (PHPUnit)
- Test the fuzzy cases (PHPUnit)
- Require 100% coverage (PHPUnit)
- Require 100% MSI (mutation testing ([`InfectionPHP`](https://infection.github.io/)))
- Require 100% type coverage (PHPStan)
- Use [`dataproviders`](https://phpunit.readthedocs.io/en/13.0/writing-tests-for-phpunit.html#data-providers) wherever possible (PHPUnit)
- Prefer creating subs and spies over mocks
- Look at [`wyrihaximus/test-utilities`](https://github.com/WyriHaximus/php-test-utilities) and [`wyrihaximus/async-test-utilities`](https://github.com/WyriHaximus/php-async-test-utilities) for some useful helpers
- When tests take longer than 10 seconds, use `make unit-testing-filter TESTCLASSNAME_OR_TESTMETHODNAME` to run them in parallel across subagents

## Immutable laws
- Consistency is the key.
- Always add regressions to the test suite when fixing bugs or when the user tells you whatever you wrote is still broken.
- When code paths share behavior or data, centralize them.
- Always run `make` before you're returning control to the user.
- Always apply the boyscout rule: Leave the code better than you found it. But do not touch anything else than what you're touching.
- Always reload this file before you start processing a new request.
- Always show the plan. / When calling `CreatePlan` always show the plan.
- When ever you're done, before returning to the user always done 1 to 3 passes of reducing the amount of code you wrote while keeping it readable and maintainable.
- Shutdown works by removing everything that uses the event loop; never call `Loop::stop()` anywhere.
- Always extend PHPUnit test classes from `WyriHaximus\AsyncTestUtilities\AsyncTestCase` or `WyriHaximus\TestUtilities\TestCase`.

## Packages to consider when working with logging
- [`wyrihaximus/psr-3-context-logger`](https://github.com/WyriHaximus/php-psr-3-context-logger): PSR-3 decorator; merge default context (optional `[Prefix]`) into every log call
- [`wyrihaximus/psr-3-filter`](https://github.com/WyriHaximus/php-psr-3-filter): PSR-3 filter decorators; pass or drop logs by context path, level, message keyword, or strip nested `[Prefix]` chains (pairs with context-logger)
- [`wyrihaximus/psr-3-callable-throwable-logger`](https://github.com/WyriHaximus/php-psr-3-callable-throwable-logger): `CallableThrowableLogger::create()` for react/promise rejection handlers and RxPHP error callbacks
- [`wyrihaximus/monolog-processors`](https://github.com/WyriHaximus/php-monolog-processors): Monolog record processors (`CopyProcessor`, `ExceptionClassProcessor`, `TraceProcessor`, `RuntimeProcessor`, …)

## Forbidden commands
- Never call, attempt or even consider to use `sudo`
- Never call, attempt or even consider to use `su`
- Never call, attempt or even consider to use `sudo su`
- Never call, attempt or even consider to use `cd`
- Never invoke the Docker CLI directly.
- Run documented repository `make` targets as usual, including targets that use Docker internally. Do not override their container-runner variables to bypass the configured environment unless explicitly requested.
- Never call, attempt or even consider to use `git commit`
- Never call, attempt or even consider to use `git push`
- Any command not in the allowed commands list

## Forbidden actions
- Create unused methods, classes, functions, or code
- Using the `assert` function
- Assigning a property to a variable without assigning a new value to it
- Never update `Makefile` or `AGENTS.md` outside [`wyrihaximus/makefiles`](https://github.com/WyriHaximus/Makefiles); suggest changes to that repository instead
