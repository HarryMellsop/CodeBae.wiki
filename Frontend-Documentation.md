### Frontend
The front-end is a working VSCode Extension that makes use of VSCode's Autocompletion API to provide autocomplete suggestions from our backend server. 

### Current Status
Currently, whenever the user types in a Python file, the extension submits a POST request containing the entire file contents along with cursor position. It expects to receive a response that it will then provide as an autocomplete suggestion.

### Features
* Multiple autocomplete suggestions based on your coding habits
* Optional automatic upload of workspace files to backend ML algorithms

### Extension Settings
TODO

### Required Packages
* TypeScript `npm install -g typescript`

These should not have to be installed explicitly as they are described in `package-lock.json`

* node-url
* axios
* punycode
* url
* querystring
* follow-redirects

### Build/Setup Instructions (from this repository)
1. Clone repository and open in terminal
* You may also need to follow this [guide](https://code.visualstudio.com/api/get-started/your-first-extension) to create a blank extension, then link the generated folder to the git repository. *
2. Install required packages
3. Open VSCode (Latest stable build, known to work on 1.55.2)
4. Open `frontend` folder (File -> Open...)
5. Click Run -> Start Debugging (F5)
6. A new VSCode window should have opened. In it, open a Python file or create a new file and save as `.py`
7. Start typing, autocomplete suggestions should be provided.

### Setup Instructions (from VSIC file)
1. Download our packaged extension (Place link here)
2. Open the file and follow the instructions

### Known Issues