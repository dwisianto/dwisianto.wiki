
# Label Studio

- conda create --name myEnv --clone base
- ls ~/.local/share/label-studio/
  - sqlite3 label_studio.sqlite3
- Disable Signup Page
  - export LABEL_STUDIO_DISABLE_SIGNUP_WITHOUT_LINK=true 
  - label-studio start --username name@gmail.com --password myPass
- projects
  - label-studio init mine
  - label-studio start mine
- label-studio --data-dir studio-directory
  - export L_S_PASS=my-pass
  - label-studio --data-dir my-dir --username my_name --password $L_S_PASS
- label-studio -db
- label-studio -p PORT
- label-studio -h

# DOCCANOlab