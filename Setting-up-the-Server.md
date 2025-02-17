# Setting up the Server
## Server Requirements
A laptop capable of running a web server with nodejs and a nodejs package manager (pnpm preferred, but npm should work)
## Downloading Server
1. Clone the github repo to the laptop
2. Open a terminal instance inside the root of the github repo
3. Install the packages with the command `pnpm i` (`npm i`)
4. Clone the `.env.sample` file and name it `.env.local`
5. Fill out required data (you may get your *FIRST* API credentials [here](https://frc-events.firstinspires.org/services/api))
6. Build the web server with the command `pnpm build` (`npm run build`)
7. Run the server with the command `pnpm start` (`npm run start`)
8. Go to `http://localhost:3000` in your browser and you should see the web interface
![Image](https://fisher.eats-too-much.pizza/i/s9Zbam)
## Importing an event
1. Type in the code of the event you want to import (usually 5 char) (ex: mdsev)
   a. Do not prefix it with a year (ex: 2024vaash)
2. Click `Set Event`
   a. It should prompt you. Make sure you export any previous data if needed first.
![Image](https://fisher.eats-too-much.pizza/i/fHn5mq)
3. Then click `Continue`
4. If you navigate to the Event Info page, you should now see populated event data.
![Image](https://fisher.hates-this.place/i/LItpzo)
NOTE: We recommend not importing until matchmaker has been ran by the FMS and uploaded to the *FIRST* API. This is usually done as soon as all teams are accounted for at an event during load-in, but sometimes it may take longer. If you have already collected prescout data on teams, then you should:
1. Export the data to a `.scouting.json` file
2. Get new data with the match schedule
3. Export that data to a second `.scouting.json` file
4. Add the match data from the second file to the first file (located at `$.matches`)
5. Import the merged `.scouting.json`