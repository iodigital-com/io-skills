# Start a new project

Turn a brief into a testable spec, try a feature with the client and build it in small steps. Each step names the skill, gives you a prompt and tells you what to check.

This tutorial uses a fictional online bike shop. The client wants visitors to be able to compare any two products in a category and order one. You start in an empty project directory and build a local trial version for the client to assess.

The [completed brief](briefing.md) lists the sample products, prices and attributes for each category. You follow one purchase from start to finish, then choose another category to check that the comparison shows the right attributes. Orders use local sample data.

The demo uses the iO shell to show what an agreement in the spec means when you order a light. In your own project, you can build and test directly from the spec. If you want to try an interaction with the client first, use the shell or build a prototype that suits that interaction better.

[Try the shop in the prototype shell](/prototypes/bike-shop/index.html?lang=en&screen=store&role=cyclist&state=ready&record=categories&format=phone&scenario=buy-light). Open ‘Front lights’, select any two products and choose ‘Compare lights’. Place a test order for one of them from the comparison. The demo uses English for its shop, review controls, product spec and design spec. The functional walkthrough and prompt results follow the tutorial language.

[Install the iO skills](install.md) by running the command below in an empty project directory. Choose your agent when prompted and start a session in that directory. Paste one prompt at a time. For your own project, choose one task from your brief. Use your own users, the actions they take and the result they expect.

```sh
npx skills add iodigital-com/io-skills --skill '*'
```

Want to try your own idea straight away? Use the [starter prompt for an empty project directory](../skills/prototype-shell.md#you-are-starting-in-an-empty-directory) to have your agent set up the project and build the first clickable scenario.

## Find out what the visitor needs to know

The client asks for “product comparison”. Before designing it, find out what decision the visitor is trying to make. Use [interview-me](../skills/interview-me.md) during your conversation with the client.

```prompt
Use interview-me. I’m the client commissioning the new feature. Visitors want to compare two products on their phones. Ask me about a recent purchase. What did the visitor need to know to make a choice? Then ask about a purchase from another category. Summarise which details appear in every comparison and which depend on the category.
```

[View example output · brief for the product comparison feature](/prototypes/bike-shop/index.html?lang=en&screen=catalog&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=output&example=briefing)

Play the client using the [completed brief](briefing.md). Explain which attribute mattered most when making the purchase. Record the confirmed goal, the sample products and the open question about comparing three products at once in `briefing.md`.

## Write the acceptance example before the first screen

Once the client confirms the shopping journey, use [spec-driven-development](../skills/spec-driven-development.md) to record what the visitor can do, which technical decisions apply and how you’ll check that the order is correct.

```prompt
Use spec-driven-development. Read briefing.md and write the product spec in English in spec/product-comparison.md. Describe how a shop visitor compares two products from the same category and orders one.

Use two acceptance examples from the brief. In the first, check that the basket and order confirmation each show one unit of the chosen product at the price shown in the comparison. In the second, choose two products from another category and compare their prices and capacities in litres.

Document the local checkout with fictional details, the shop’s HTML, CSS and JavaScript modules, and the browser tests with Playwright. Leave comparing three products at once as an open question.
```

[View example output · product spec with acceptance examples](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=spec)

Review the first example with the client and ask them to point to either product. Can you tell from the spec which item, quantity and price should appear on the confirmation?

## Decide what needs to sit together on a phone

The shopping journey is agreed. The client now needs to see whether a visitor can tell which value belongs to which product on a narrow screen. Give the spec to [design-spec](../skills/design-spec.md).

```prompt
Use design-spec with spec/product-comparison.md. In spec/product-comparison.design.md, sketch the shop, category, comparison and basket in English for phone and desktop. Show how a visitor compares the two values for each attribute and selects a product. Sketch both examples from the spec. Which rows change when you switch categories?
```

[View example output · design spec for the comparison screen](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=design)

Look at the phone wireframe and find the same details on screen. Ask a colleague which product costs more, what they get for the difference and which button selects that product. If the columns are confusing, revise the wireframe.

## Let the client try the shopping journey

Use [prototype-shell](../skills/prototype-shell.md) to create a project copy of the bundled starter. The starter comes with a different example. This prompt asks your agent to create the shop’s screens and sample data in that copy.

```prompt
Use prototype-shell. Create a project copy in prototype-review/ with the sample products from briefing.md. Follow the spec and design to support selecting two products within a category and comparing them with the appropriate rows. Each purchase button should add one chosen item. Connect the basket to a local test checkout with sample details. Give me a shop entry link and a shareable link that opens the comparison from the first acceptance example at phone width.
```

[View example output · interactive comparison of both lights](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light)

The example output opens a comparison. [Try another category](/prototypes/bike-shop/index.html?lang=en&screen=catalog&role=cyclist&state=ready&record=bags&format=phone&scenario=buy-light) and choose any two products. Do the values in both columns match the brief? Choose ‘Copy situation link’, open it in another window and check that the same two products appear.

## Record the decision from the review

Suppose a member of the shop team reads “3 hours” during the review and asks which setting that refers to. The client wants the setting to stay next to each value even after scrolling. Record this refinement first with [spec-driven-development](../skills/spec-driven-development.md).

```prompt
Use spec-driven-development to record this confirmed decision in spec/product-comparison.md. On a phone, each light shows the setting directly beside the run time, for example ‘3 hours on the highest setting’. Add an acceptance example for both models. Then use design-spec and prototype-shell to update the sketch and the mobile comparison in the project copy.
```

[View example output · review decision on run time at the highest setting](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=output&example=review-decision)

Open the comparison at phone width and scroll to run time. Can you still see which setting was used for each value? Does the client want to show the journey to colleagues after the review? Copy the verified link to this comparison and replace `<review-link>` in this optional prompt for [functional-analysis](../skills/functional-analysis.md).

```prompt
Use functional-analysis with spec/product-comparison.md. In spec/FA.md, write a short explanation in English for a shop colleague demonstrating the shopping journey. Use the labels shown on screen. Place <review-link> beside the step where the visitor compares run times. Open the link in a fresh session to check that it shows the right comparison.
```

[View example output · comparison walkthrough for the client](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=fa)

## Choose a first part you can demonstrate

Once the client approves the design, use [planning-and-task-breakdown](../skills/planning-and-task-breakdown.md). Make the tasks small enough to review the category-specific rows early.

```prompt
Use planning-and-task-breakdown with spec/product-comparison.md. Plan a local browser app in app/. Start in the shop and build selection and comparison for one category. In a second demonstration, show how the comparison rows change with the category. Then plan the basket and local test checkout. Give each task a user action, visible outcome and test.
```

[View example output · build plan from selection to test order](/prototypes/bike-shop/index.html?lang=en&screen=catalog&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=output&example=plan-new)

The first task is small enough if you can select two products in a category and compare them on a phone while checkout is still to come.

## Build the comparison, then the purchase

Use [incremental-implementation](../skills/incremental-implementation.md) once the plan is approved. With [test-driven-development](../skills/test-driven-development.md), first show which behaviour is still missing in the working app.

```prompt
Use incremental-implementation and test-driven-development in app/. Start with a failing behaviour test for the two comparisons in the spec. For each pair, check that the rows match the category and that the price and values in each column match that product in the brief. Build this step, rerun the tests and give me the test command.
```

[View example output · behaviour test for the comparison rows](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=output&example=test-compare)

Check both phone views against the [product data in the brief](briefing.md). Then choose a different pair within one category. Do you see the details for exactly those two products?

```prompt
Use test-driven-development to test the purchase from the first acceptance example. Start with an empty basket, compare two products and choose ‘Add to basket’ for one of them. Check that the basket contains exactly one unit of the chosen product at the price in the brief. Complete the local test order with fictional details and check the same item, quantity and price on the confirmation. Show the failure first, implement the interaction and rerun the comparison tests too.
```

[View example output · test that only the chosen model reaches confirmation](/prototypes/bike-shop/index.html?lang=en&screen=confirmation&role=cyclist&state=ready&record=route-800&format=phone&scenario=buy-light&doc=output&example=test-order)

## Review the change against the shopping agreement

Once the tests pass, use [code-review-and-quality](../skills/code-review-and-quality.md). Ask the reviewer to follow the chosen product from comparison to confirmation.

```prompt
Use code-review-and-quality on the change in app/. Compare the implementation and tests with spec/product-comparison.md. Check the comparison rows for each category, the product ID behind each purchase button and where the confirmation gets its total. For each finding, give its location in the code, its effect on the visitor and a way to reproduce it.
```

[View example output · code review of the comparison, basket and confirmation](/prototypes/bike-shop/index.html?lang=en&screen=basket&role=cyclist&state=ready&record=route-800&format=phone&scenario=buy-light&doc=output&example=review)

Fix findings about the agreed behaviour and rerun the affected tests. If comparing three models at once comes up again, record the client’s decision in the spec first. Update the affected screens, tests and any functional analysis when you agree a change.

## Decide whether the practice version is ready for handover

Use [shipping-and-launch](../skills/shipping-and-launch.md) when someone else needs to assess the tested version.

```prompt
Use shipping-and-launch for the local handover. Start the shopping journey on the shop page at phone width. Order one of the two lights you compared and check the selected model, quantity and price on the confirmation. Then compare two bags and two locks and check the attributes for each category. Connect each acceptance point to an observation or test, record the version and start instructions, and identify the decision still with the client.
```

[View example output · handover of the tested shopping journey](/prototypes/bike-shop/index.html?lang=en&screen=confirmation&role=cyclist&state=ready&record=route-800&format=phone&scenario=buy-light&doc=output&example=handover)

A colleague can now check the handover by starting on the shop homepage, comparing two products, ordering one and checking the confirmation against the expected result in the spec.
