# Using CantusDB Locally

---

## Starting Up

**1. Open Docker Desktop**

Open Docker from your Applications folder. Wait until you see the **whale icon** in the menu bar at the top-right of your screen. This means Docker is ready.

**2. Open Terminal**

Click the magnifying glass in the top right of your screen to search for **Applications**, type **Terminal**, press Enter.

**3. Navigate to the CantusDB folder**

Type this and press Enter:

```
cd ~/Documents/CantusDB-Local/CantusDB-production
```

**4. Start the application**

```
docker compose up -d
```

Wait about 30 seconds for the prompt to return.

**5. Open your browser**

Go to **http://localhost**, click Log in, and enter your username and password.

---

## Shutting Down

When you are finished, open Terminal and run:

```
cd ~/Documents/CantusDB-production
```

```
docker compose down
```

---

## If Something Goes Wrong

**"No configuration file provided"**
You skipped Step 3. Run `cd ~/Documents/CantusDB-production` first, then try again.

**The whale icon is not in the menu bar**
Docker is not running. Open it from Applications and wait for the whale to appear, then start from Step 3.

**The page won't load**
Make sure you ran `docker compose up -d` and that the prompt returned before opening the browser. Try waiting another 30 seconds and refreshing.
