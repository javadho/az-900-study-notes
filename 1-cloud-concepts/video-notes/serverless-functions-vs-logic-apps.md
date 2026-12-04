# Azure serverless - Functions vs Logic Apps

[← Back to Describe cloud concepts](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure serverless - Functions vs Logic Apps — John Savill](https://www.youtube.com/watch?v=-xeJGiMw5OE&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/serverless-functions-vs-logic-apps/ecf880debc6de8d9e1592928d7df172f3cf13e2f.png" width="540" alt="Diagram" />

*Triggers start either service. Solid boxes = on the board, dashed boxes = added context.*

## Summary

Serverless means you never see or manage the servers your work runs on. Azure handles them, scales them up and down for you, and on a consumption-based plan you pay only while your work is actually running. Serverless services are event driven: they sit idle until something happens, such as a file landing in storage, a message arriving in a queue, a timer going off or an HTTP (REST) call. That event is called a trigger.

The board shows two serverless services that react to those triggers. Azure Functions runs small pieces of code you write (C#, JavaScript, Python and others). A normal function is stateless, meaning it remembers nothing between runs; Durable Functions is the extension that adds state so you can chain steps into long-running workflows. Azure Logic Apps does the same kind of automation with no or low code: you author a workflow visually, dragging steps into a flow, and each step uses a connector to talk to another service. Pick Functions when you want to write code; pick Logic Apps when you want to assemble a workflow from ready-made connectors.

## AZ-900 exam tips

- "Serverless" on the exam = you don't manage servers, it scales automatically, and you pay per execution (consumption based). Azure Functions and Azure Logic Apps are the two classic serverless answers.

- Code vs no code: a scenario that says "developers write code" points to Azure Functions; "visual designer", "no code", "low code" or "workflow" points to Azure Logic Apps.

- Both are event driven. Typical triggers: a timer/schedule, an HTTP request, a new blob in storage, or a message in a queue.

- Functions are stateless by default. If a question needs a function to keep state or orchestrate several steps, the answer is Durable Functions.

- Logic Apps' strength is connectors: Microsoft Learn now lists 1,400+ prebuilt connectors for Azure, Microsoft 365, SaaS apps and on-premises systems.

- Board vs current Azure: the board just says "consumption based". Microsoft Learn now calls the Flex Consumption plan the recommended serverless plan for Functions; the original Consumption plan is labelled legacy, and Linux hosting on it retires after 30 September 2028. AZ-900 still tests only the concept: pay only when your code runs.
