# Omarchy Water Reminder

A fullscreen water reminder for Omarchy that interrupts you every 45 minutes, whether you are idle or actively working. It takes over your entire screen with a custom figlet art message and stays until you dismiss it with Ctrl+W.

---

## How it works

- A systemd user timer fires every 45 minutes, time-based not idle-based
- A script spawns a fullscreen terminal on every connected monitor
- It picks a random message from your .txt files and displays it centered on screen
- Press Ctrl+W to dismiss

---

## Requirements

- Omarchy (Arch + Hyprland)
- figlet (optional, for generating your own message art)

---

## Install

Clone the repo:

    git clone https://github.com/yourusername/your-repo-name.git
    cd your-repo-name

Copy scripts to ~/.local/bin:

    cp omarchy-water-reminder ~/.local/bin/
    cp omarchy-water-reminder-cmd ~/.local/bin/
    chmod +x ~/.local/bin/omarchy-water-reminder
    chmod +x ~/.local/bin/omarchy-water-reminder-cmd

Copy the Hyprland window rules config:

    mkdir -p ~/.config/omarchy/water-reminder
    cp hyprland.conf ~/.config/omarchy/water-reminder/

Add this line to your ~/.config/hypr/hyprland.conf:

    source = ~/.config/omarchy/water-reminder/hyprland.conf

Reload Hyprland:

    hyprctl reload

Save the session environment so the systemd service can talk to Hyprland:

    cat > ~/.config/omarchy/water-reminder/env << EOF
    WAYLAND_DISPLAY=${WAYLAND_DISPLAY:-wayland-1}
    HYPRLAND_INSTANCE_SIGNATURE=${HYPRLAND_INSTANCE_SIGNATURE:-}
    DISPLAY=${DISPLAY:-:0}
    EOF

Install and enable the systemd timer:

    mkdir -p ~/.config/systemd/user
    cp omarchy-water-reminder.service ~/.config/systemd/user/
    cp omarchy-water-reminder.timer ~/.config/systemd/user/
    systemctl --user daemon-reload
    systemctl --user enable --now omarchy-water-reminder.timer

The first reminder fires 45 minutes after install and then every 45 minutes after that. It starts automatically on every login.

---

## Adding messages

Messages are .txt files stored in:

    ~/.config/omarchy/water-reminder/messages/

Create the folder:

    mkdir -p ~/.config/omarchy/water-reminder/messages

Paste your figlet art into text files and save them there:

    ~/.config/omarchy/water-reminder/messages/1.txt
    ~/.config/omarchy/water-reminder/messages/2.txt
    ~/.config/omarchy/water-reminder/messages/3.txt

The script picks one randomly every time the reminder fires. You can add or remove files anytime without touching the script.

---

## Generating figlet art

Install figlet:

    sudo pacman -S figlet

Try different fonts to find one that fits your screen:

    figlet -f small "Drink Water"
    figlet -f mini "Drink Water"
    figlet -f term "Drink Water"

Check the dimensions of the output:

    figlet -f small "Drink Water" | wc -l
    figlet -f small "Drink Water" | awk '{ print length }' | sort -n | tail -1

The first command gives the line count, the second gives the longest line width. Once happy with the result, save it directly to a file:

    figlet -f small "Drink Water" > ~/.config/omarchy/water-reminder/messages/1.txt

---

## Testing

Trigger the reminder immediately:

    systemctl --user start omarchy-water-reminder.service

To test with a short interval like 30 seconds, stop the timer, edit the file, and restart:

    systemctl --user stop omarchy-water-reminder.timer
    nvim ~/.config/systemd/user/omarchy-water-reminder.timer

Change both lines to:

    OnActiveSec=30s
    OnUnitActiveSec=30s

Then reload and start:

    systemctl --user daemon-reload
    systemctl --user start omarchy-water-reminder.timer

---

## Changing the interval

Edit the timer file:

    nvim ~/.config/systemd/user/omarchy-water-reminder.timer

Change these two lines to whatever interval you want:

    OnActiveSec=45min
    OnUnitActiveSec=45min

Reload and restart:

    systemctl --user daemon-reload
    systemctl --user restart omarchy-water-reminder.timer

---

## Check timer status

    systemctl --user status omarchy-water-reminder.timer
    systemctl --user list-timers omarchy-water-reminder.timer

---

## Uninstall

    systemctl --user disable --now omarchy-water-reminder.timer
    systemctl --user stop omarchy-water-reminder.service
    rm ~/.config/systemd/user/omarchy-water-reminder.service
    rm ~/.config/systemd/user/omarchy-water-reminder.timer
    rm ~/.local/bin/omarchy-water-reminder
    rm ~/.local/bin/omarchy-water-reminder-cmd
    rm -rf ~/.config/omarchy/water-reminder
    systemctl --user daemon-reload

Also remove the source line from ~/.config/hypr/hyprland.conf and run hyprctl reload.

---

## Files

    omarchy-water-reminder         Launcher, spawns one terminal per monitor
    omarchy-water-reminder-cmd     Runs inside the terminal, displays random message
    hyprland.conf                  Hyprland window rules (fullscreen, float, pin)
    omarchy-water-reminder.service systemd service unit
    omarchy-water-reminder.timer   systemd timer unit, default 45 min interval
