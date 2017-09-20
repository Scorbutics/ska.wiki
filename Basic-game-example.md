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

	void Game::init() {
		/* Configure inputs types */
		addInputContext<KeyboardInputPongContext>(ska::EnumContextManager::CONTEXT_MAP);
		addInputContext<ska::KeyboardInputGUIContext>(ska::EnumContextManager::CONTEXT_GUI);

		ska::GUI::MENU_DEFAULT_THEME_PATH = "." FILE_SEPARATOR "Resources" FILE_SEPARATOR "Menu" FILE_SEPARATOR "start_screen_theme" FILE_SEPARATOR;
		ska::SDLFont::DEFAULT_FONT_FILE = "." FILE_SEPARATOR "Resources" FILE_SEPARATOR "Fonts" FILE_SEPARATOR "FiraSans-Medium.ttf";
		navigateToState<StateScreenTitle>();
	}

	int Game::onTerminate(ska::TerminateProcessException& tpe) {
		SKA_LOG_MESSAGE(tpe.what());
		return 0;
	}

	int Game::onException(ska::GenericException& e) {
		/* Handles Generics Game exceptions */
		std::cerr << e.what() << std::endl;
		return 0;
	}
I'll state by explaining the definition of `std::unique_ptr<ska::GameApp> ska::GameApp::get()`.