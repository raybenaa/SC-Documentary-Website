# SC_Documentary-Website

## ALOHA
Consists of the ViperX robot [follower] and a teleoperation system, involving a WindowX robot [leader] for joint-space mapping. 
Teleoperation system: joint-space mapping using a smaller robot instead of task-space mapping. 
Why is this effective?
Less computation, less latency + high-bandwidth control.
Weight of robot prevents the user from moving too fast, dampening small vibrations.
https://arxiv.org/html/2011.02508v1
Joint-space mapping: synchronises arm motion (human) to a robots’ internal joints. 
Task-space mapping: synchronises the arm’s ‘position’ with that of the robot via kinematic scaling.

# Problems with current robots
With the robots themselves: Fine manipulation tasks are difficult and expensive, requiring accurate sensors and careful calibration. 
→ Solution: Use end-to-end imitation learning to enable low-cost and imprecise hardware to perform these tasks via teleoperation! 2 components of the system: 
#1 Teleoperation system + #2 Imitation learning algorithm
Why is this effective? A closed-loop policy can react instead of having to ‘anticipate’ the reactions of the environment. 
Analogy: Humans don’t have super precise proprioception/dexterity/coordination, but we can do tasks involving complex physics/actions relatively mindlessly (ie. opening a bottle!) because we react to the different positions of the cap and the lid instead of trying to anticipate where it moves

## Problems with this solution 
###### This is a Heading h6

## Emphasis

*This text will be italic*  
_This will also be italic_

**This text will be bold**  
__This will also be bold__

_You **can** combine them_

## Lists

### Unordered

* Item 1
* Item 2
* Item 2a
* Item 2b
    * Item 3a
    * Item 3b

### Ordered

1. Item 1
2. Item 2
3. Item 3
    1. Item 3a
    2. Item 3b

## Images

![This is an alt text.](/image/Markdown-mark.svg "This is a sample image.")

## Links

You may be using [Markdown Live Preview](https://markdownlivepreview.com/).

## Blockquotes

> Markdown is a lightweight markup language with plain-text-formatting syntax, created in 2004 by John Gruber with Aaron Swartz.
>
>> Markdown is often used to format readme files, for writing messages in online discussion forums, and to create rich text using a plain text editor.

## Tables

| Left columns  | Right columns |
| ------------- |:-------------:|
| left foo      | right foo     |
| left bar      | right bar     |
| left baz      | right baz     |

## Blocks of code

```
let message = 'Hello world';
alert(message);
```

## Mermaid diagrams
```mermaid
graph TD
  A[Start] --> B{Decision}
  B -->|Yes| C[Finish]
  B -->|No| D[Alternate]
```

## Inline code

This web site is using `markedjs/marked`.
