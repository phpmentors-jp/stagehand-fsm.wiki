## Stagehand_FSM - A finite state machine

 [![Total Downloads](https://poser.pugx.org/piece/stagehand-fsm/downloads.png)](https://packagist.org/packages/piece/stagehand-fsm) [![Latest Stable Version](https://poser.pugx.org/piece/stagehand-fsm/v/stable.png)](https://packagist.org/packages/piece/stagehand-fsm) [![Latest Unstable Version](https://poser.pugx.org/piece/stagehand-fsm/v/unstable.png)](https://packagist.org/packages/piece/stagehand-fsm)

Stagehand_FSM is a [finite state machine](https://en.wikipedia.org/wiki/Finite-state_machine) (FSM).

Manual state management makes code complex, decreases intentionality. By using Stagehand_FSM, state management code can be declaratively represented in the form of FSM. This makes code simpler, increases intentionality.

Stagehand_FSM can be used as an infrastructure for [domain-specific languages](http://en.wikipedia.org/wiki/Domain-specific_language) (DSLs). Examples are workflow engines, page flow engines such as [Piece_Flow](https://github.com/piece/piece-flow).

```
<?php
use Stagehand\FSM\StateMachine\StateMachineBuilder;

$stateMachineBuilder = new StateMachineBuilder();
$stateMachineBuilder->addState('locked');
$stateMachineBuilder->addState('unlocked');
$stateMachineBuilder->setStartState('locked');
$stateMachineBuilder->addTransition('locked', 'insertCoin', 'unlocked');
$stateMachineBuilder->addTransition('unlocked', 'pass', 'locked');
$stateMachine = $stateMachineBuilder->getStateMachine();

$stateMachine->start();
echo $stateMachine->getCurrentState()->getStateID() . PHP_EOL; // "locked"
$stateMachine->triggerEvent('insertCoin');
echo $stateMachine->getCurrentState()->getStateID() . PHP_EOL; // "unlocked"
$stateMachine->triggerEvent('pass');
echo $stateMachine->getCurrentState()->getStateID() . PHP_EOL; // "locked"
```

### Features

* Activities (Do Actions)
* Entry Actions
* Exit Actions
* Transition Actions
* Guards
* Initial Pseudo State
* Final State
* User-Defined Payload

### Requirements

* PHP 5.3.2 or greater

### Installation

| **Package** | **Version** | **Stability** | **Release Date** | **License** | |
|-------------------|-----------|--------|------------|-------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **Stagehand_FSM** | **2.0.0** | stable | 2013-08-01 | [The BSD 2-Clause License](http://opensource.org/licenses/BSD-2-Clause) | [Release Notes](https://github.com/piece/stagehand-fsm/releases/tag/v2.0.0) |

Stagehand_FSM can be installed using [Composer](http://getcomposer.org/) or [PEAR](http://pear.php.net/). The following sections explain how to install Stagehand_FSM.

#### Composer

First, add the dependency to **piece/stagehand-fsm** into your **composer.json** file as the following:

```json
{
    "require": {
        "piece/stagehand-fsm": ">=2.0.0"
    }
}
```

Second, update your dependencies as the following:

```console
composer update piece/stagehand-fsm
```

#### PEAR

```console
pear config-set auto_discover 1
pear install pear.piece-framework.com/Stagehand_FSM
```

### Documentation

* [Release Notes](https://github.com/piece/stagehand-fsm/releases)

### Source

#### Browse Source Code

[Browse Source Code](https://github.com/piece/stagehand-fsm)

#### Git Access

```console
git clone https://github.com/piece/stagehand-fsm.git
```

### Support

If you find a bug or have a question, or want to request a feature, create an issue or pull request for it on [Issues](https://github.com/piece/stagehand-fsm/issues).

### Copyright

Copyright (c) 2006-2008, 2011-2013 KUBO Atsuhiro &lt;kubo@iteman.jp&gt;, All rights reserved.

### License

[The BSD 2-Clause License](http://opensource.org/licenses/BSD-2-Clause)
