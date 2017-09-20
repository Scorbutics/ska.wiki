# How to use ska engine : your pong game !

## First step : sub class GameApp (or GameCore)
	#pragma once
	#include "Core/GameCore.h"
	#include "ECS/EntityManager.h"
	#include "Draw/VectorDrawableContainer.h"
	#include "Audio/SoundRenderer.h"
	#include "Data/Events/ExtensibleGameEventDispatcher.h"

	using GameBase = ska::GameCore<ska::EntityManager, ska::ExtensibleGameEventDispatcher<>, ska::VectorDrawableContainer, ska::SoundRenderer>;
	class Game : 
		public GameBase {

	public:
		Game() = default;
		void init();
		virtual ~Game() = default;

	private:
		int onTerminate(ska::TerminateProcessException & tpe) override;
		int onException(ska::GenericException & e) override;
	};
As you can see, we redefine a custom GameCore with every template classes specified.
We will not describe every template class used here, but be aware that those are "basics" classes defined in the engine (ska::EntityManager, ska::ExtensibleGameEventDispatcher<>, ska::VectorDrawableContainer and ska::SoundRenderer).
Then, we override virtual members needed by the GameApp.

The current implementation of the Game class is here :
	#include "Game.h"
	#include "Inputs/KeyboardInputGUIContext.h"
	#include "StateScreenTitle.h"
	#include "Draw/SDLFont.h"
	#include "KeyboardInputPongContext.h"

	std::unique_ptr<ska::GameApp> ska::GameApp::get() {
		auto wgc = std::make_unique<Game>();
		wgc->init();
		return wgc;
	}

I'll start by explaining the definition of `std::unique_ptr<ska::GameApp> ska::GameApp::get()`.
Ska engine embeds its own main function, meaning that we do not manage application lifetime.
By doing this, we force the user to define a special function that returns a pointer of GameApp instance.
The GameApp instance is obviously subclassed by a user class, because GameApp is abstract.
This is why we create a unique_ptr of our Game class that will be returned.

	int Game::onTerminate(ska::TerminateProcessException& tpe) {
		SKA_LOG_MESSAGE(tpe.what());
		return 0;
	}

	int Game::onException(ska::GenericException& e) {
		/* Handles Generics Game exceptions */
		std::cerr << e.what() << std::endl;
		return 0;
	}

Those lines define a way to react to 2 types of exceptions that can occur in the engine : a one thrown when we want to quit, another one when we have an error.

