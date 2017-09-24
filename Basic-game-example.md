# How to use ska engine : your pong game !

## First step : sub class GameApp (or GameCore)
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
I will not describe every template class used here, but be aware that those are "basics" classes defined in the engine (ska::EntityManager, ska::ExtensibleGameEventDispatcher<>, ska::VectorDrawableContainer and ska::SoundRenderer).
Then, we override virtual members needed by the GameApp.

The current implementation of the Game class is here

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
Here, we just want to log when something weird happens. I won't explain here the "SKA_LOG_MESSAGE" in details, just keep in mind that it's a way to log without production code overhead, meaning that it's based on the fact you compile on "Debug" or "Release". When compiling for production code, you compile a "Release" build, meaning that you won't log the TeminateProcessException message.

Then, there is the init piece of code : 

	void Game::init() {
		/* Configure inputs types */
		addInputContext<KeyboardInputPongContext>(ska::EnumContextManager::CONTEXT_MAP);
		addInputContext<ska::KeyboardInputGUIContext>(ska::EnumContextManager::CONTEXT_GUI);

		ska::GUI::MENU_DEFAULT_THEME_PATH = "." FILE_SEPARATOR "Resources" FILE_SEPARATOR "Menu" FILE_SEPARATOR "start_screen_theme" FILE_SEPARATOR;
		ska::SDLFont::DEFAULT_FONT_FILE = "." FILE_SEPARATOR "Resources" FILE_SEPARATOR "Fonts" FILE_SEPARATOR "FiraSans-Medium.ttf";
		navigateToState<StateScreenTitle>();
	}

Wow, a lot of new code here ! 
Let's get it step by step. First, the two "addInputContext". The use of this is setting the way we query input.
Here, we can notice that we'll use Keyboard (and mouse) as input method and we define two ways to query it : first, the Pong context which is used when we are in the main state of the game (when we play) and the GUI context, used to manage the clicks on buttons, windows, etc....
The GUI context is embedded with the engine. The "KeyboardInputPongContext" is a special input context created to suit the game needs. 
Let's see the details and explain it step by step : 

	#pragma once
	#include "Inputs/KeyboardInputContext.h"

	class KeyboardInputPongContext : public ska::KeyboardInputContext {
	public:
		explicit KeyboardInputPongContext(ska::RawInputListener& ril);
		virtual ~KeyboardInputPongContext() = default;

	protected:
		virtual void buildCodeMap(std::unordered_map<int, ska::InputAction>& codeMap, std::unordered_map<int, ska::InputToggle>& toggles) override;
	};

As you can see, it's just a specialization of ska::KeyboardInputContext, but we redefine the code map. Why ? because in a pong game, you have only 2 controls : move the bar up, move the bar down. 
That's why we have this implementation : 

	#include <SDL.h>
	#include "Inputs/RawInputListener.h"
	#include "KeyboardInputPongContext.h"


	KeyboardInputPongContext::KeyboardInputPongContext(ska::RawInputListener& ril) : 
		KeyboardInputContext(ril) {
	}

	void KeyboardInputPongContext::buildCodeMap(std::unordered_map<int, ska::InputAction>& codeMap, std::unordered_map<int, ska::InputToggle>& toggles) {
		toggles[SDL_SCANCODE_W] = ska::MoveUp;
		toggles[SDL_SCANCODE_S] = ska::MoveDown;
	}

Now let's go back to the Game class : 

	ska::GUI::MENU_DEFAULT_THEME_PATH = "." FILE_SEPARATOR "Resources" FILE_SEPARATOR "Menu" FILE_SEPARATOR "start_screen_theme" FILE_SEPARATOR;
	ska::SDLFont::DEFAULT_FONT_FILE = "." FILE_SEPARATOR "Resources" FILE_SEPARATOR "Fonts" FILE_SEPARATOR "FiraSans-Medium.ttf";

In order to personnalize paths were we store some default configurations. Those lines setup folders configurations for GUI and Font.

Then, the first step into our game : how we go to StateScreenTitle : 

	navigateToState<StateScreenTitle>();

This simple line is the common way to instantiate a (first !) game state and go for it. Until this line, the user doesn't see anything (or only the window, depending on what you do in the Game class).

On really simple games, you can do everything without any state, but it quickly becomes unmanageable. Splitting your game in several states is a good practice to write better code (and respect the open closed principle).

## Second step : a game state to display a screen title

Now that we have a nice way to start our game, let's make a screen title : the StateScreenTitle.


