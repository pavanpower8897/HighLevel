1. Imagine you're building a house
Building a house involves several responsibilities:




10






1. Structural construction.
2. Electrical installation.
3. Plumbing.
4. Interior design and carpentry.
5. Painting.
6. Landscaping.
Now imagine assigning all these responsibilities to one person.

Can that person build a house? Possibly, if the house is small and they have all the necessary skills.

But as the project becomes more complex, problems emerge.
2. Why do we separate these responsibilities?
Let's understand the four reasons.
A. Different expertise
Consider electrical work and plumbing.

An electrician understands:
- Electrical wiring.
- Circuit breakers.
- Load distribution.
- Earthing and safety.
A plumber understands:
- Water pressure.
- Pipe sizing.
- Drainage.
- Leakage prevention.
Although both work inside the same house, their knowledge requirements are different.

Would you expect an electrician to make plumbing decisions?

Not necessarily.

The same principle applies to software.

A developer building business logic shouldn't necessarily need expertise in:
- Network routing.
- TLS certificates.
- Connection pooling.
- Service discovery.
That's why we separate these responsibilities.
B. Different tools
Every responsibility requires different tools.
Responsibility	Tools
Structural work	Cement, steel, concrete mixer
Electrical	Wires, multimeter, circuit breakers
Plumbing	Pipes, valves, pressure testing equipment
Carpentry	Saw, drill, measuring tools
Painting	Brushes, rollers, spray equipment
Imagine giving a plumber a multimeter and asking them to complete electrical wiring.

The tool doesn't match the responsibility.

In software, the same thing happens.

For example:
- Business logic needs domain models and application code.
- Networking needs proxies and routing configuration.
- Databases need query optimisation and storage mechanisms.
Separating concerns allows each responsibility to use the appropriate tools.
C. Different workflows
This is a particularly important point.

Construction doesn't happen as one continuous activity.

Some activities have dependencies.

For example:
Simplified house construction workflow
1. Foundation
   
   Prepare the ground and build the foundation.
2. Structural construction
   
   Build columns, beams and walls.
3. Electrical and plumbing
   
   Install concealed wiring and pipes before closing walls.
4. Finishing
   
   Plaster, paint and install fixtures.
5. Interior work
   
   Install furniture and complete the interiors.

Different teams have different workflows and schedules.

If the electrical team needs to change something, it shouldn't automatically require the entire structural team to redo its work.

There may be coordination and dependencies, but responsibilities remain distinct.

Software equivalent: You should be able to modify your vendor integration logic without unnecessarily changing the core fleet management workflow.
D. Different maintenance requirements
Imagine a water pipe starts leaking after two years.

Who should fix it?

The plumbing team.

You don't need to bring back the structural engineering team, electrician and interior designer to diagnose a normal plumbing issue.

This is one of the biggest benefits of separation of concerns.

Changes and failures can be contained within the responsibility that owns them.
3. Now let's understand unnecessary dependencies
This is the most important part of your question.

Imagine the electrician installs wiring inside a wall.

But instead of using an independent electrical design, they make their wiring dependent on the exact positioning of the plumbing pipes.

Now imagine the plumber changes the pipe layout.

What happens?

The electrician may need to redesign the wiring.

One team's change creates work for another team.

This is called unnecessary coupling.
Poorly separated responsibilities
Electrical work

Plumbing work

Interior work

Changing one responsibility frequently forces changes in the others.

Better separated responsibilities
Electrical


Plumbing


Interior



Each team works independently within agreed construction plans and interfaces.

Notice something important:

The electrical and plumbing teams still need to coordinate.

For example, they need to agree on where pipes and wires will run.

Separation of concerns doesn't mean eliminating all dependencies.

It means eliminating unnecessary dependencies while preserving necessary coordination.
4. Why shouldn't we just create more components?
Now imagine you hire a separate contractor for every tiny activity:
- One person to install each electrical switch.
- One person to install each socket.
- One person to install each individual pipe.
- One person to install each door handle.
You now have 50 contractors.

Has the construction become simpler?

Not necessarily.

You have created:
- More coordination.
- More communication.
- More handoffs.
- More management overhead.
- More opportunities for misunderstanding.
This is exactly what happens when engineers unnecessarily split an application into too many microservices.

The objective is not maximum separation.

The objective is the right separation.
5. The deeper mental model
Let's bring everything together.
Good separation of concerns
Independent responsibilities
Separate

Different expertise, tools, workflows and maintenance.
Clear boundaries
Defined

Each team knows what it owns and where its responsibility ends.
Necessary coordination
Connected

Teams agree on interfaces, dimensions and dependencies.
Independent changes
Enabled

One responsibility can evolve without unnecessarily disturbing others.

6. A question to develop your strategic thinking
Imagine the homeowner decides to change the interior design after construction.

They want to replace wooden flooring with marble flooring.

Which responsibilities should ideally be affected?

Think about:
- Does the electrical team need to redesign everything?
- Does the plumbing team need to redo all its work?
- Does the structural team need to be involved?
- What if the new flooring adds significant weight to the building?
The interesting answer is that most teams shouldn't need to redo their work, but the structural team might need to validate the additional load.

Why?

Because some dependencies are unnecessary, while others are legitimate engineering constraints.

This is the distinction I want you to internalise:

Separation of concerns is not about making every responsibility independent of everything else.

It is about ensuring that a change in one responsibility affects another only when there is a genuine dependency.

That's the foundation of good architecture.


First, let's refine your question:

"Explain the principle of separation of concerns using analogies from different domains."

Now, let's understand this from first principles.
1. What is separation of concerns?
Imagine you're building a house.

You have different responsibilities:
- An architect designs the structure.
- An electrician handles electrical systems.
- A plumber handles water systems.
- A carpenter handles doors and furniture.
Could one person do everything? Technically, yes.

But should they?

Probably not, especially as the project becomes more complex.

Why?

Because each responsibility requires different expertise, tools, workflows and maintenance.

Separation of concerns means dividing a complex system into independent responsibilities, where each component focuses on solving a particular problem.

The objective isn't simply to create more components.

The objective is to reduce unnecessary dependencies between responsibilities.
2. Analogies across different domains
A. Restaurant business




4






Imagine running a restaurant.

You have three major responsibilities:
1. Kitchen: Preparing food.
2. Front desk: Taking orders and collecting payments.
3. Delivery: Delivering food to customers.
Imagine asking the chef to:
- Prepare food.
- Take customer orders.
- Collect payments.
- Manage delivery riders.
- Track delivery locations.
The chef might manage everything when the restaurant has five customers.

But what happens when you receive 1,000 orders?

The chef becomes a bottleneck.

Instead, separate these responsibilities.
Component	Responsibility
Kitchen	Food preparation
Order management	Order processing
Payment system	Payment collection
Delivery team	Order delivery
Engineering connection:

Your application should focus on business logic, while the networking infrastructure should handle networking.

Just like the chef shouldn't need to manage delivery logistics, your application shouldn't need to manage every networking concern.
B. Airport operations




4






An airport has multiple independent responsibilities.
- Air traffic control manages aircraft movements.
- Security manages passenger screening.
- Baggage handling manages luggage.
- Ground staff manage boarding and aircraft turnaround.
Why not put everything under one system?

Because these responsibilities have different operational requirements.

For example, baggage handling shouldn't stop because the security screening system is temporarily experiencing an issue.

This illustrates another important benefit:

Failure isolation.

When responsibilities are separated properly, a failure in one component doesn't automatically bring down the others.

Engineering connection:

Imagine your EV fleet system has:
- Vehicle telemetry ingestion.
- Battery swap allocation.
- Fleet availability management.
- Billing.
If billing experiences an outage, vehicle telemetry should ideally continue working.

The architecture should prevent unnecessary coupling between these workflows.
C. Operating system




6






This is a particularly interesting engineering analogy.

An operating system separates responsibilities:
- Process management.
- Memory management.
- File management.
- Device management.
- Networking.
Imagine an application developer having to directly control RAM allocation, CPU scheduling and disk hardware every time they write a program.

That would be extremely complicated.

Instead, the operating system provides abstractions.

The application requests memory without needing to understand every hardware detail.

Engineering connection:

This is similar to Kuma.

Your application wants to communicate with another service.

It shouldn't need to implement service discovery, mTLS, connection management and traffic routing itself.

Envoy abstracts those networking responsibilities.

Kuma manages the configuration.

Your application focuses on business operations.
D. Human body










Different organs perform different functions.
- Heart: Circulates blood.
- Lungs: Exchange oxygen and carbon dioxide.
- Kidneys: Filter blood and regulate fluid balance.
- Digestive system: Processes nutrients.
Imagine the heart trying to perform digestion as well.

That would be an inefficient design.

But there's a deeper lesson here.

Separation doesn't mean isolation.

All these organs communicate and depend on each other.

They have separate responsibilities but work together through well-defined interfaces and biological mechanisms.

Engineering connection:

Microservices should have clearly defined responsibilities, but they still need APIs, events and contracts to collaborate.

Too much coupling creates complexity.

Too much isolation creates communication overhead.

The goal is balanced independence.
E. Organisation and management
intactone.com


Imagine a company with 500 employees.

You have:
- Engineering.
- Product.
- Sales.
- Finance.
- Operations.
Would you ask every engineer to negotiate contracts, manage payroll and acquire customers?

No.

Each department develops specialised capabilities.

But they must coordinate towards a common business objective.

Engineering connection:

This is closely related to domain-driven design.

Different domains should own different business responsibilities.

For example:
- Driver service owns driver-related capabilities.
- Fleet service owns vehicle-related capabilities.
- Billing service owns billing capabilities.
Each domain has its own logic and ownership.
3. The deeper engineering principles behind separation of concerns
Now let's go one level deeper.

Separation of concerns is not just about dividing responsibilities. It produces several important architectural benefits.
Four benefits
1. Reduced complexity

Each component needs to understand fewer responsibilities.


2. Failure isolation

A problem in one responsibility doesn't unnecessarily affect others.


3. Independent evolution

You can change one component without rewriting everything else, provided its contracts remain compatible.


4. Clear ownership

Teams can own specific responsibilities and improve them independently.



4. An important distinction: Separation of concerns doesn't mean creating more services
This is where many engineers misunderstand the principle.

Imagine you have a simple application.

You create:
- User service.
- User validation service.
- User formatting service.
- User response service.
- User logging service.
Now you have five services instead of one.

Have you improved the architecture?

Not necessarily.

You might have introduced:
- More network calls.
- More deployment complexity.
- More failure points.
- More operational overhead.
The important distinction:

Separate responsibilities, not necessarily deployment units.

You can achieve separation of concerns inside a single application using modules, packages and well-defined interfaces.

Only introduce separate services when independent deployment, scaling, ownership or isolation justifies the additional complexity.
5. Apply the principle to your EV architecture
Let's take an example from your fleet management system.

Suppose you're building a battery swap workflow.

A poorly structured design might look like this:
One large component

Telemetry ingestion + Vehicle availability + Swap allocation + Vendor integration + Billing + Notifications

Every change potentially affects unrelated responsibilities.

A better separation:
Battery Swap Workflow

Telemetry

Collect vehicle data


Fleet management

Manage vehicle state


Swap allocation

Choose swap station


Vendor integration

Communicate with vendors


Billing

Calculate charges


Notifications

Inform stakeholders




Now consider a requirement change:

The telemetry vendor changes its API.

With proper separation, ideally, you change the vendor integration layer without changing the battery swap allocation business logic.

That's the real value.
6. Test your strategic thinking
Let's try a scenario.

Your EV business is growing, and you want to integrate three new telemetry vendors.

Each vendor has:
- Different APIs.
- Different authentication mechanisms.
- Different data formats.
- Different retry mechanisms.
Question: How would you design the system?
A. Implement all three vendor integrations directly inside the fleet management business logic.
B. Create a common vendor integration layer that normalises vendor-specific data into a standard internal format.
C. Create three completely independent fleet management systems, one for each vendor.

Evaluate my answer
The one principle I want you to remember
Whenever you encounter a complex system, ask:
1. What are the different responsibilities?
2. Which responsibilities are currently coupled unnecessarily?
3. Can they evolve independently?
4. If one fails, will the others be affected?
5. What is the simplest interface through which they can collaborate?
A great architecture doesn't eliminate complexity. It puts complexity in the right places, so that each component only needs to understand what it is responsible for.
