# Stagehand_FSM

A finite state machine

[![Total Downloads](https://poser.pugx.org/phpmentors/stagehand-fsm/downloads.png)](https://packagist.org/packages/phpmentors/stagehand-fsm)
[![Latest Stable Version](https://poser.pugx.org/phpmentors/stagehand-fsm/v/stable.png)](https://packagist.org/packages/phpmentors/stagehand-fsm)
[![Latest Unstable Version](https://poser.pugx.org/phpmentors/stagehand-fsm/v/unstable.png)](https://packagist.org/packages/phpmentors/stagehand-fsm)

`Stagehand_FSM` is a [finite state machine](https://en.wikipedia.org/wiki/Finite-state_machine).

Manual state management makes code complex, decreases intentionality. By using `Stagehand_FSM`, state management code can be declaratively represented in the form of FSM. This makes code simpler, increases intentionality.

`Stagehand_FSM` can be used as an infrastructure for [domain-specific languages](http://en.wikipedia.org/wiki/Domain-specific_language) (DSLs). Examples are workflow engines such as [Workflower](https://github.com/phpmentors-jp/workflower), pageflow engines such as [PHPMentorsPageflowerBundle](https://github.com/phpmentors-jp/pageflower-bundle).

```php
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

## Features

* Activities (do actions)
* Entry actions
* Exit actions
* Transition actions
* Transition logging
* Guards
* Initial pseudo state
* Final state
* User-defined payload
* User-defined event dispatcher for the state machine events

## Requirements

* PHP `5.3.9` or greater
* [Domain Kata](https://github.com/phpmentors-jp/domain-kata/wiki) `1.4.0` or greater
* [Symfony EventDispatcher component](http://symfony.com/doc/current/components/event_dispatcher/index.html) `2.8.0` or greater

## Installation

`Stagehand_FSM` can be installed using [Composer](http://getcomposer.org/).

Add the dependency to `phpmentors/stagehand-fsm` into your `composer.json` file as the following:

Stable version:

```
composer require phpmentors/stagehand-fsm "2.5.*"
```

Development version:

```
composer require phpmentors/stagehand-fsm "~3.0@dev"
```

## Documentation

* [Release Notes](https://github.com/phpmentors-jp/stagehand-fsm/releases)

## Source

### Browse Source Code

[Browse Source Code](https://github.com/phpmentors-jp/stagehand-fsm)

### Git Access

```console
git clone https://github.com/phpmentors-jp/stagehand-fsm.git
```

## Support

If you find a bug or have a question, or want to request a feature, create an issue or pull request for it on [Issues](https://github.com/phpmentors-jp/stagehand-fsm/issues).

## Copyright

Copyright (c) 2006-2008, 2011-2017 KUBO Atsuhiro, All rights reserved.

## License

[The BSD 2-Clause License](http://opensource.org/licenses/BSD-2-Clause)
