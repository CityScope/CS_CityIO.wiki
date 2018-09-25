This page will show how to run the server script locally

# steps

1. install [node and npm](https://nodejs.org/en/#download)

2. install typescript using your favourite shell.
  ``` npm install -g typescript ```

3. clone this repository
```
git clone https://github.com/mitmedialab/cityioserver --depth=1

cd cityioserver
```

4. gather and install local dependencies

```
npm install
```

5. build and run

    ``` npm run build ```

From next time you reboot, You will need to cd to the directory and 
run this.
  
6. check in your browser (http://localhost:8080)

# tested OSs
- MacOS 10.12
- Windows 10 (Enterprise build=15063.332)
- Ubuntu 16.04 (production server @ media lab)