# Write a testable spec

In a specification (or spec), you agree on what a user should be able to do, which constraints the team must work within and how you’ll know the feature works.

## What goes into a spec?

Take a team that wants to open registration for a session with ten places. Its spec could be this short.

- **Goal and scope.** A colleague can book a place and see immediately whether they got it. Cancellations are outside the scope of this first version.
- **Constraints.** Only colleagues with a work account can book. The session can have at most ten confirmed places, even when two people try to book the last place at the same time.
- **Stack and libraries.** This team builds the form in its existing React app, uses React Hook Form as it does for its other forms, and stores registrations in its existing PostgreSQL database.
- **Success criteria.** With nine registrations confirmed, have two colleagues try to book the last place at the same time. One sees a confirmation and the other sees that the session is full. The participant list now has ten names. Then try booking a place in an empty session while signed out. The app asks you to sign in and the participant list stays empty.
- **Open question.** Does the organiser want to offer a waiting list once the session is full?

A constraint limits the possible solutions for this feature. A success criterion gives the client and the team a situation, an action and an outcome they can check. For technical decisions, name the language, framework or library the team has agreed to use. Reference the version in use when compatibility matters. If a choice is still open, record what the team needs to decide.

## Example prompt

> Use our brief to write a spec for session registration. Include the agreed capacity limit and the tools we already use for forms and storage. Give an acceptance example for two colleagues trying to book the last place at the same time. Record what the organiser still needs to decide.

## What do you get?

A spec the client can use to review the behaviour and the team can use to build and test it. For an existing feature, describe what changes and refer back to the project decisions that apply. You can use [constraint-driven-development](constraint-driven-development.md) to record project-wide quality thresholds. To try an interaction together, use [prototype-shell](prototype-shell.md) to discuss the screen and its spec side by side.
