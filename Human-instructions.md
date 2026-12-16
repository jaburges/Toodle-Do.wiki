[Home](Home) / For people

## Start with one device

You can start offline. Add a server later for cross-device sync, recurring successors, imports, Home Assistant and ordinary AI agents. The public apps are distributed **as source**, not as a signed installer. Get the complete project, including the shared `vault` folder:

```sh
git clone https://github.com/jaburges/Toodle-Do.git
cd Toodle-Do
```

**iPhone or Mac, OS 26 or newer.** On a Mac with Xcode 26 or later, open `Apple/ToodleDo.xcodeproj`. Choose **Toodle-Do iOS** and an iPhone simulator, or **Toodle-Do macOS** and My Mac. Press ⌘R. To install on your own iPhone, use your own signing team, unique bundle IDs and a matching App Group for the app and widget. See [Apple setup](https://github.com/jaburges/Toodle-Do/blob/main/docs/xcode-cloud.md). If you already received a TestFlight invitation, install that build instead.

**Windows.** Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) on Windows. From the checkout, run `dotnet run --project windows/ToodleDo -c Release` as a normal user. See [Windows builds and shortcuts](https://github.com/jaburges/Toodle-Do/blob/main/windows/README.md) for a portable folder.

## Make your first list

1. On Apple devices choose **Continue offline** or [connect a server](#connect-a-server). On Windows you can work offline immediately.
2. Open **Work** and add “Pack for the conference”. On iPhone tap **+** beside the title; on Windows use **Ctrl+N**, type the title and press Enter.
3. Open the task. Add steps such as “Charge headphones” and “Pack badge”. Set priority to **High**. A star is independent of priority.
4. Plan it for **Today**. This changes when you want to work on it, not when it is due. Add a deadline for Friday and a separate reminder for Thursday. Today also surfaces due and overdue work.
5. Complete a step, then the task. Completing a recurring task creates its next occurrence on the **server** after sync.

On iPhone, swipe the **landscape** to change lists or tap the arrows beside the title. Swipe an individual **row** for task actions. Check the assigned actions before swiping all the way. Tap the profile picture → **General settings** to change gestures and the five navigation slots. Tap an empty **+** slot to configure it. Set a list's color or override its automatic icon in that list's settings.

## Widgets, voice and alerts

- **iPhone:** Open the app once, then hold the Home Screen → Edit → Add Widget → Toodle-Do → **Next up & My Day**. Small shows your next task; medium shows a count, up to three rows and **+**. Tap a title to open it. Tapping the circle queues completion; **reopen Toodle-Do to apply it**. A reminder can still fire until then.
- **Siri and Shortcuts:** Find Toodle-Do actions in Shortcuts. Try **Quick Add**, **My Day**, **Complete Task** or **Reschedule Task**. For a supported iPhone, save Quick Add with Title set to **Ask Each Time**, then choose it in **Settings → Action Button → Shortcut**.
- **Notifications:** Allow notifications on your device and set a future reminder. A due date alone isn't an Apple app alert. Open the app after remote edits so it can refresh local notifications. Windows also supports scheduled notifications.
- **Apple Reminders:** Choose **Link to Apple Reminders** on an ordinary task and allow access. This creates a **one-way copy**. Edits in Reminders don't update Toodle-Do. The linked copy handles alerts on that device. Avoid enabling duplicate alerts elsewhere.

[More about Apple integrations](https://github.com/jaburges/Toodle-Do/blob/main/Apple/System.md)

## Connect a server

Use [Docker or Hostinger](Docker-and-Hostinger), [Unraid](Unraid) or [Home Assistant OS](Home-Assistant). Use **one server for your devices**, not one per device.

1. On Apple, use first-run setup or **Profile → Sync server**. On Windows, select **Connect**.
2. Enter the trusted server root, e.g. `https://tasks.example.org`, and its **owner token**. Don't append `/v1` or `/mcp`. `localhost` on a phone means the phone.
3. Confirm the address before connecting: the first sync can upload pending ordinary edits. Add a test task on one device, sync and open the other, then complete it there and confirm the change returns.
4. If the same task changed on two devices, review the conflict before overwriting anything. [Offline sync details](https://github.com/jaburges/Toodle-Do/blob/main/Apple/Store.md)

## What can an agent see?

All ordinary lists on this single-owner server are readable by the server and by any enabled read, suggest or write agent. [Set up access and review proposals](Connect-an-agent). There is no sharing between independent user accounts.

Apple's **Privacy & encryption** opens a separate, experimental [local vault](https://github.com/jaburges/Toodle-Do/blob/main/Apple/Vault.md) with hybrid post-quantum key protection. It doesn't convert existing tasks or sync vault items to ordinary agents, Siri, Home Assistant or widgets. Keep encrypted backups and the recovery code separately.
