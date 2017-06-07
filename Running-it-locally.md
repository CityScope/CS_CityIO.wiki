This page will show how to run the server script locally

# steps

1. install [node and npm](https://nodejs.org/en/#download)

2. install typescript
  ``` npm install -g typescript ```

3. clone this repository
```
git clone https://github.com/mitmedialab/cityioserver -depth=1

cd cityioserver
```


3. gather local dependencies
  ``` npm install ```

4. get **firebase_credentials.json** from Yasushi

    you can optionally [create a firebase project and use the credential file from that](https://firebase.google.com/docs/admin/setup) (under 'Initialize the SDK'). Note that the program expects a 'firebase_credentials.json' right under this repo directory, so rename the file to 'firebase_credentials.json'. 

5. build and run
  ``` npm run build ```

5. check in your browser (http://localhost:8080)

# tested OSs
- MacOS 10.12
- Windows 10 (Enterprise build=15063.332)
- Ubuntu 16.04 (production server @ media lab)