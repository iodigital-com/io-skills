# Add a product comparison to an existing shop

Add a feature to a live site by finding the existing agreements in the code and spec, specifying what changes and reviewing the design before connecting it to the existing basket. Each step links to the skill to use at that point.

Wobble Wheel is a fictional children’s bike shop selling front lights, bike bags and bike locks. The webshop has a page for each product, a working basket and checkout. Visitors have to switch between product pages to weigh up two models. The client wants visitors to compare any two distinct models in a category as the range grows.

A shopper wants to know whether the more expensive product is a better fit. The attributes that matter depend on the category. Run time might decide the choice between two lights, while capacity might decide the choice between two bags.

The [completed brief](briefing.md) lists the sample products, their prices and the attributes visitors want to compare in each category.

In this demo you can try a purchase in the iO shell. In your own project you can also test the agreed behaviour directly. For example, check that the model the shopper selects appears in the basket. To walk through the purchase with the client, you could use a test version of the existing shop.

[Start a test order in the shop](/prototypes/bike-shop/index.html?lang=en&screen=store&role=cyclist&state=ready&record=categories&format=phone&scenario=buy-light&tutorial=existing-project). Open ‘Front lights’, select two lights and compare their run times on the highest setting. Order one using the sample details and check that the confirmation shows the model you chose. The demo uses English for its shop, review controls, product spec and design spec. The functional walkthrough and prompt results follow the tutorial language.

**Follow along in your own project.** [Install the skills](install.md) in the existing shop repository. Give the agent the start instructions, catalog data and current agreements from Git or Confluence. With the demo alone, you can follow the brief, review the design and try the shopping journey in the shell.

Have a working app without a spec or prototype? Use the [starter prompt for an existing app](../skills/prototype-shell.md#you-have-an-app-without-a-spec-or-prototype) to document one task people can do today and open your own screens in the prototype UI.

## Map the current shopping journey

Use [context-engineering](../skills/context-engineering.md) before deciding where the comparison belongs. Find out which product details the shop already has and how a product page adds an item to the basket.

```prompt
Use context-engineering. Trace an existing purchase from the product page to the order confirmation. Find how the product page adds the chosen item to the basket and which test covers that action. For each attribute in the brief, find out where the shop gets the data. Compare your findings with our Git spec or Confluence analysis. Which details are missing or inconsistent, and who can clarify them?
```

[View example output · current shopping journey and available product data](/prototypes/bike-shop/index.html?lang=en&screen=catalog&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&tutorial=existing-project&doc=output&example=context)

Record the build and document version. If a product lists a run time without a setting, ask the client which setting was used. That tells you whether the figures can be compared.

## Understand the choice the shopper wants to make

Use [interview-me](../skills/interview-me.md) if “compare products” is the entire brief. Ask the client to answer with an actual conversation from the shop in mind.

```prompt
Use interview-me. I’m the client commissioning the new feature. Ask me about a recent purchase where a shopper considered two products. Which detail helped them decide? Then ask about a purchase in another category. Ask one question at a time and summarise what the visitor wants to do after comparing, what the first release should cover and which questions remain open.
```

[View example output · brief for the product comparison feature](/prototypes/bike-shop/index.html?lang=en&screen=catalog&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&tutorial=existing-project&doc=output&example=briefing)

The client confirms that in the first release a visitor chooses two distinct products from one category. Price matters for every product. The other attributes come from the brief and vary by category. Comparing three products at once remains an open question.

## Record the new agreement in the project spec

Use [spec-driven-development](../skills/spec-driven-development.md) once the client approves comparing two models. The existing analysis describes how to order from a product page. Specify that shoppers can also order from the comparison and that either route should add the same item to the basket.

```prompt
Use spec-driven-development. Record in our English product spec in Git how a shopper compares two products from one category and orders one. Describe what happens with zero, one and two products selected and how the shopper can replace a selection. Use the data from the brief for two acceptance examples. In the first, follow the chosen product from comparison to order confirmation. In the second, show which comparison rows change for a different category. Include a check of the existing purchase from a product page. Link the previous analysis and record which decisions from the brief are still open.
```

[View example output · product spec for comparing models and ordering the chosen one](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&tutorial=existing-project&doc=spec)

Check the spec against the [product data in the brief](briefing.md). Note the price of the product you plan to order. Once you choose it, the basket and confirmation should each show one unit of that product at that price. If the spec is in a separate repository, link the agreed commit to the implementation task.

## Design selection and comparison for a phone

Use [design-spec](../skills/design-spec.md) when you know what a shopper wants to do and want to discuss with the client where the corresponding controls belong on a phone.

```prompt
Use design-spec with the approved spec and existing category card. Write the design spec in English. Sketch the category on a phone with no selection, one product selected and two distinct products selected. Show how to replace a selection. Sketch both acceptance examples using the comparison attributes in the spec. For each product, show which values belong to it and which existing purchase button adds it to the basket.
```

[View example output · phone wireframe with a purchase button for each model](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&tutorial=existing-project&doc=design)

Ask a colleague to choose a product in the phone wireframe and point out its purchase button. Have them use that button in the demo. Does the basket show one unit of the chosen product at the price shown in the comparison?

## Review the feature in the clickable prototype

Ask the client to compare two products in the prototype, explain which attribute helped them choose and add their choice to the basket. Use [prototype-shell](../skills/prototype-shell.md) when you want to run this review using your own project’s components.

```prompt
Use prototype-shell to build the comparison in our project copy. Start on the shop page and let visitors choose any two products in each category. Show the attributes from the brief and connect the purchase buttons to the existing basket and local test checkout. Give me a shareable phone view with the two products from the first acceptance example and let me try a different pair from the shop.
```

[View example output · compare the run times of two front lights on a phone](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&tutorial=existing-project)

Choose ‘Copy situation link’ for the comparison. Open the copied link and check that the same two products appear side by side. [Try a different category](/prototypes/bike-shop/index.html?lang=en&screen=catalog&role=cyclist&state=ready&record=bags&format=phone&scenario=buy-light&tutorial=existing-project). Select two products there. In the comparison, choose ‘Add to basket’ under the one you want to order. Check that the basket contains one unit of that product at the price shown.

## Write the walkthrough for the client

Use [functional-analysis](../skills/functional-analysis.md) if the client wants a short functional explanation alongside the prototype. Give the agent the approved spec and the situation link you just checked. You can also go straight to planning the build.

```prompt
Use functional-analysis. Extend the existing shop guide for a member of staff demonstrating the comparison. Use the acceptance example in the spec that matches the supplied situation link. Describe how a visitor selects two products, checks their differences and finds the chosen product in the basket. Place the link beside the comparison step and use the button labels from the prototype.
```

[View example output · comparison walkthrough for the client](/prototypes/bike-shop/index.html?lang=en&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&tutorial=existing-project&doc=fa)

A colleague should be able to open the comparison from the guide and recognise which of the two lights they chose when they reach the basket.

## Plan the extension around existing components

Use [planning-and-task-breakdown](../skills/planning-and-task-breakdown.md) once the client has reviewed the first version. You are changing an existing screen and introducing a new one. Plan the work so there is something to demonstrate along the way.

```prompt
Use planning-and-task-breakdown. Use the Git spec and existing components to plan two demonstrations. In the first, show how a visitor selects two products and how the comparison changes for a different category from the spec. In the second, connect the purchase button to the existing basket and test checkout. For each step, name the files involved, a visible outcome and an existing purchase route to retest.
```

[View example output · build plan for the comparison and existing basket](/prototypes/bike-shop/index.html?lang=en&screen=catalog&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&tutorial=existing-project&doc=output&example=plan-existing)

In the first demo, let the client pick two models. Compare two lights, then two bags. For the lights, the client should be able to read brightness and run time. For the bags, they should see capacity and mounting position. The basket connection can wait for this demo.

## Build the comparison and connect the basket

Use [incremental-implementation](../skills/incremental-implementation.md) and [test-driven-development](../skills/test-driven-development.md) once the plan is approved.

```prompt
Use incremental-implementation and test-driven-development. Start with a failing test that compares two products from one category. Repeat the test with a pair from a different category. For each pair, check the attributes and values against the brief. Then connect the basket. Order one product from each pair, starting with an empty basket each time. Check that the basket and test order confirmation each show exactly one unit of the chosen product with the order details required by the spec. Also run the existing tests for adding an item from a product page.
```

[View example output · tests for the new and existing shopping journeys](/prototypes/bike-shop/index.html?lang=en&screen=basket&role=cyclist&state=ready&record=route-800&format=phone&scenario=buy-light&tutorial=existing-project&doc=output&example=test-existing)

Clear one of the two selections and pick a different model. Open the comparison and check that the newly selected model appears in the table. Place a test order with the sample details and check that the model, quantity and price match from basket to confirmation.

## Review the feature for release

Use [code-review-and-quality](../skills/code-review-and-quality.md) and [shipping-and-launch](../skills/shipping-and-launch.md) when the comparison and basket integration work.

```prompt
Use code-review-and-quality with the agreed Git spec. Check selecting and replacing two models, the attributes for each category and both purchase buttons. Repeat the purchase from an existing product page. Use shipping-and-launch to record the tested build, scenarios covered, results and open decisions for the client.
```

[View example output · release assessment for the new comparison feature](/prototypes/bike-shop/index.html?lang=en&screen=confirmation&role=cyclist&state=ready&record=route-800&format=phone&scenario=buy-light&tutorial=existing-project&doc=output&example=release)

Ask the client to compare and order in the release candidate. Record the result on the implementation PR. With separate repositories, link the implementation PR to the agreed spec commit and link back to the implementation PR from the spec PR.
