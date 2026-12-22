# Astra Computer Addons

The first extension points I reached for were the practical ones: a new terminal command, a focused application, or a module that gives scripts another useful tool. They live on the server, while an application also needs a client side face.

That split matters most for applications. The server owns their state and decides what each action means, then a client factory draws the result. It keeps the decision making in one place even when different clients are looking at it.

## Register commands applications and script modules

I start by creating deferred registers through `AstronauticsAstraApi`, then attach them to the addon event bus from the mod constructor. Once those are in place, each feature has a home in the registry.

```java
public final class ExampleAstraContent {
    public static final DeferredRegister<AstraComputerCommand> COMMANDS =
            AstronauticsAstraApi.createCommands(ExampleMod.MOD_ID);
    public static final DeferredRegister<AstraComputerApplication> APPLICATIONS =
            AstronauticsAstraApi.createApplications(ExampleMod.MOD_ID);
    public static final DeferredRegister<AstraScriptModule> SCRIPT_MODULES =
            AstronauticsAstraApi.createScriptModules(ExampleMod.MOD_ID);

    static {
        COMMANDS.register("hello", HelloCommand::new);
        APPLICATIONS.register("status", StatusApplication::new);
        SCRIPT_MODULES.register("tools", ToolsScriptModule::new);
    }
}
```

```java
@Mod(ExampleMod.MOD_ID)
public final class ExampleMod {
    public static final String MOD_ID = "example";

    public ExampleMod(IEventBus modEventBus) {
        AstronauticsAstraApi.attachCommands(modEventBus, ExampleAstraContent.COMMANDS);
        AstronauticsAstraApi.attachApplications(modEventBus, ExampleAstraContent.APPLICATIONS);
        AstronauticsAstraApi.attachScriptModules(modEventBus, ExampleAstraContent.SCRIPT_MODULES);
    }
}
```

Each registration keeps the addon namespace that owns it. Players can type a short path like `hello` or the full id `example:hello`; when more than one entry fits, the terminal says so instead of guessing which one they meant.

Commands and script modules run on the server. Clients do not need those classes just to type a command but the server must have the addon installed. Applications need their server registration and a matching client factory wherever players open them.

`AstronauticsAstraApi.commands()` and `applications()` return immutable lists sorted by id. `commandsNamed` `applicationsNamed` and `scriptModulesNamed` provide the matching lookup behavior used by the terminal.

## Add a command

A command only needs to implement `AstraComputerCommand`. Its `usage` string is what players see in `help`, while `aliases` lets a command answer to another name when that feels natural.

```java
public final class HelloCommand implements AstraComputerCommand {
    @Override
    public String usage() {
        return "hello [name]";
    }

    @Override
    public AstraComputerCommandResult execute(AstraComputerCommandContext context) {
        String name = context.arguments().isEmpty() ? "operator" : context.arguments().getFirst();
        return AstraComputerCommandResult.success(context.workingDirectory(), "hello " + name);
    }
}
```

The command runs on the server. Its context contains the server level computer position and id player storage command name arguments and working directory. Validate arguments before using them and return the directory that should become the terminal working directory.

`AstraComputerCommandResult.success` returns output lines. `error` returns a message `clear` clears the terminal and `launch` opens a registered application. Results are limited to 80 lines of 512 characters each.

Long running work can use `AstraComputerAsyncCommand`. Its completion callback returns an `AstraComputerCommandResult`, and its output callback can stream lines while the command is running. Game state changes still belong on the server thread.

`AstraComputerAsyncCommand` still extends `AstraComputerCommand` so it must also provide `execute`. When the terminal accepts an async command it calls `executeAsync` and waits for the completion callback.

The terminal checks that the player still has the matching computer menu open and remains within range before accepting a command. It also limits input to 512 characters and runs at most one submitted command per tick through one menu.

`AstraComputerCommandContext.storage()` exposes `AstraComputerStorageService`. It provides `homeDirectory` `normalizePath` `isDirectory` `isRegularFile` `exists` `size` `usedBytes` `usage` `list` `readText` `writeText` `makeDirectory` `touch` `copyFile` `move` and `remove`.

```java
String path = context.storage().normalizePath(requestedPath, context.workingDirectory());
if (!context.storage().isRegularFile(path, "/")) {
    return AstraComputerCommandResult.error(context.workingDirectory(), "file not found");
}
String contents = context.storage().readText(path, "/");
return AstraComputerCommandResult.success(context.workingDirectory(), contents);
```

## Build an application

An application implements `AstraComputerApplication` on the server. `open` creates its first state; after that, `handleInput` receives each action and its client supplied data.

```java
public final class StatusApplication implements AstraComputerApplication {
    @Override
    public String usage() {
        return "status";
    }

    @Override
    public AstraComputerApplicationResult open(AstraComputerApplicationContext context) {
        CompoundTag state = new CompoundTag();
        state.putString("name", context.player().getName().getString());
        return AstraComputerApplicationResult.open(state);
    }

    @Override
    public AstraComputerApplicationResult handleInput(AstraComputerApplicationContext context,
                                                       CompoundTag state, String action,
                                                       CompoundTag input) {
        if (action.equals("close")) return AstraComputerApplicationResult.close(state);
        return AstraComputerApplicationResult.update(state);
    }
}
```

`AstraComputerApplicationContext` gives the server level computer position and id player storage arguments and working directory. Treat `input` as client supplied data and check it before making changes.

The returned state is saved with the computer. `open` sends a full snapshot and `update(state)` sends another one; `update(state, clientUpdate)` sends a smaller delta when that is all the client needs. `close(state)` closes the application and clears its saved state.

The active application belongs to the computer rather than to one screen. Only the active application can receive input and the server sends updates to players with that computer open.

The application registry is synchronized to clients. The client interface code is still an addon class so install the addon on every side that needs to display that application.

## Register the client interface

The client side needs a factory registered under the same id. I keep that registration in a client only event subscriber because the factory draws with client classes.

```java
@EventBusSubscriber(modid = ExampleMod.MOD_ID, value = Dist.CLIENT,
        bus = EventBusSubscriber.Bus.MOD)
public final class ExampleClientEvents {
    @SubscribeEvent
    public static void registerScreens(RegisterMenuScreensEvent event) {
        AstraComputerApplicationClientRegistry.register(
                ResourceLocation.fromNamespaceAndPath(ExampleMod.MOD_ID, "status"),
                StatusApplicationClient::new);
    }
}
```

The client side implements `AstraComputerApplicationClient` to render the interface and handle input. Its `update` method receives a full snapshot or a delta from the server, and `screen.sendApplicationInput(action, input)` sends actions back through the open computer menu.

```java
public final class StatusApplicationClient implements AstraComputerApplicationClient {
    private final AstraComputerScreen screen;
    private String name;

    public StatusApplicationClient(AstraComputerScreen screen, CompoundTag state) {
        this.screen = screen;
        update(state, true);
    }

    @Override
    public void update(CompoundTag state, boolean snapshot) {
        name = state.getString("name");
    }

    @Override
    public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
        graphics.drawString(screen.applicationFont(), "hello " + name,
                11, 25, 0xFFB8B8B8, false);
    }

    @Override
    public boolean keyPressed(int keyCode, int scanCode, int modifiers) {
        return false;
    }

    @Override
    public boolean charTyped(char codePoint, int modifiers) {
        return false;
    }

    @Override
    public boolean mouseClicked(double mouseX, double mouseY, int button) {
        return false;
    }
}
```

An input method returns `true` when the application handled that input. The client registry rejects duplicate ids and returns no client when a matching factory was not registered.

If the server opens an application without a client factory, the terminal shows `application ui is not available` and clears the local application view. The server application remains active, so each player needs a client that can display it.

## Add a script module

A script module is where an addon can give the little language another capability. An `AstraScriptModule` registers functions or values with `AstraScriptModuleBuilder`; each native function gets the shared execution context and its script arguments.

`AstraScriptExecutionContext` gives a module access to the computer and working directory. It also provides typed helpers for reading string number table and boolean arguments and a method to change the script working directory.

```java
public final class ToolsScriptModule implements AstraScriptModule {
    @Override
    public void register(AstraScriptModuleBuilder builder) {
        builder.registerValue("Greeting", "hello");
        builder.registerFunction("PlayerName", (context, arguments) ->
                context.computer().player().getName().getString());
    }
}
```

Scripts can then use the addon module by its full id or path.

```lua
local tools = require("example:tools")
print(tools.Greeting .. " " .. tools:PlayerName())
```

`require` checks registered script modules first and then looks for a Lua file under the computer working directory. `Modules:GetModule` only looks for a registered module. The module builder rejects duplicate names and accepts names that start with a letter or underscore and continue with letters numbers or underscores.

The built in `os` module works with the computer virtual file system and exposes `ReadFile` `WriteFile` `ListFiles` `OpenFile` `Exists` `IsDirectory` `MakeDirectory` `Remove` `CurrentDirectory` `ChangeDirectory` `UsedBytes` `FileCount` and `WhoAmI`.

`input` exposes `KeyCode` `IsKeyDown` `HideScreen` and `ShowScreen`. `shipmodule` exposes `SetVelocity` `SetWorldVelocity` `GetVelocity` `GetTargetVelocity` `HasVelocityTarget` `ClearVelocity` `SetRotationVelocity` `GetRotationVelocity` `GetTargetRotationVelocity` `HasRotationVelocityTarget` and `ClearRotationVelocity`.

`shipmodule` needs a computer on a Sable ship with a Ship Computation Module. Its calls fail with an error when that context is missing.

## Runtime limits and ownership

Scripts run on the server, but they only see what the runtime and registered modules deliberately expose. There is no general Java environment hiding behind the language, which keeps the boundary understandable for both addon authors and players. File modules resolve inside that computer's storage, and the storage service rejects paths outside the computer root and symbolic links.

The current runtime accepts up to 256 Ki characters of source 20,000 tokens and 20,000 instructions between waits. It limits one execution slice to two seconds 64 nested calls and 8 MiB of allocated script values. Output is capped at 40,000 characters. `wait` yields for a whole number of ticks from 1 through 1,000,000 before continuing.

At most two scripts can run for one computer at a time and two scripts can execute at once across the server. Scripts waiting for an execution slot have a 30 second queue limit. The engine also limits script call depth and output size.

Scripts stop when the owner cancels with `Ctrl+C` or when the computer unloads or is removed. Scripts and their local variables do not persist across those events.
