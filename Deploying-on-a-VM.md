To deploy this project on a VM:
- `git clone https://github.com/BweakfastClub/Foodora.git`
- Then change directory to `Foodora`
- `docker pull mongo`
- `docker build -t foodora/backend .` [Dot is important it tells what directory to use to build image from, in our case Foodora directory]
- `docker-compose -f docker-compose.yml up -d foodora`
- Then you will get log message saying done
