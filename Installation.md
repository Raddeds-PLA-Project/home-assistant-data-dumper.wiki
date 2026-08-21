# Installation

## Official Repository:
- In your Home Assistant, go to Settings > Apps (formerly Addons) > Install app > triple-dots (top-right) > Repositories
- Add the "Radded's Personal Life Automation Project" repository:
`https://github.com/Raddeds-PLA-Project/home-assistant-addon-repo`
- Return to "App Store" and scroll down until you see "Radded's Personal Life Automation Project"
- Install "Radded's Home Assistant Data Dumper"

## Development installation options:

### Clone from the source repository:
- Obtain terminal access to your instance (I recommend the official "Advanced Terminal & SSH" app!)
- Clone the repo (with `git clone --recursive https://github.com/Raddeds-PLA-Project/home-assistant-data-dumper` ) into your Home Assistant `/root/addons` (or `/root/apps`) folder
- In Home Assistant, go to Settings > Apps (formerly Addons) > Install App > Local Apps and install "Radded's Home Assistant Data Dumper"
    - You may have to use "Check for Updates" first!
- Once installed, you can develop the app using VSCode's Remote SSH feature.

### Dev container (for local development)

> [!WARNING]
> This method has bugs and may not be as reliable as cloning from source.

- Dependencies: Docker, Python, Git
- Clone this repo to your system with `git clone --recursive https://github.com/Raddeds-PLA-Project/home-assistant-data-dumper`
- Open it with Visual Studio Code
- Run the Dev Container (you may be prompted to install a few extensions)
- Once the container is running, go to Terminal -> Run Task -> Start Home Assistant and continue from "Existing HA instance" above.
- Follow the steps from "Clone from the source repository" to install the app