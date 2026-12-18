# iSite crawler worker

Playwright-based event scraper worker for the iSite Hub. It pulls upcoming sports and concert schedules across our venues, saves them to CSV/data outputs, and runs each crawler file sequentially (crawler-1, crawler-2, crawler-3, etc.) so the Pi doesn't choke on memory.

## Quick Setup

1. Clone the repo and install dependencies:
   ```
   bash 
   git clone https://github.com/ananquay15x9/Bot-Tracker.git
   cd isite-crawler-worker
   npm install
   npx palywright install chromium
   ```
2. Add local .env file (not tracked in git)
3. Make sure the device is connected to Tailscale so it can talk to the hub
   ```
   sudo tailscale up
   tailscale ip -4
   ```

## Using a USB drive (optional, helps a little)
A USB drive adds storage, not memory, but it keeps the browser's temporary files and the worker's saved results off the SD card and out of RAM. Plug it into a **blue (USB 3) port**, then:
```
lsblk -f                                   # find it, usually /dev/sda1
sudo mkfs.ext4 -L events /dev/sda1         # ERASES the drive - check the name first!
sudo mkdir -p /mnt/events
echo 'LABEL=events /mnt/events ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a && df -h /mnt/events         # should show the drive's size
bash setup-worker.sh --usb /mnt/events     # instead of plain  bash setup-worker.sh
```

## Crawler files
They are in the `crawlers/` folder. **To update one, just copy the new file over it** - no changes needed to your file, the worker adapts it by itself. You can keep running them in VS Code exactly as before. Which venue each scraper belongs to, and its category, is in `registry.json`; a new scraper you add to a file shows up on its own (under "Other") until you list it there.

## Everyday commands
```
sudo systemctl status isite-crawler-worker      is it running?
sudo journalctl -u isite-crawler-worker -f      watch what it is doing
sudo systemctl restart isite-crawler-worker     after changing .env
```
