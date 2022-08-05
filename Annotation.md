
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

```
# conda create --name ls22Py38
#
# conda create --name ls22py38 python==3.8
#



#
# label-studio init mine
# label-studio start mine

ANA_ENV=/mlstorage/service/ana/envs/ls22
LS_BIN=${ANA_ENV}/bin/label-studio
LS_HOST=localhost
LS_PORT=8090

export LS0_USER_PASS=abcde
export LS1_USER_NAME=d1@gmail.com
export LS2_USER_NAME=d1@gmail.com
export LS0_DAT_DIR=~/.local/share/label-studio
export LS1_DAT_DIR=${LS0_DAT_DIR}1
export LS2_DAT_DIR=${LS0_DAT_DIR}2



# Disable Signup Page
export LABEL_STUDIO_DISABLE_SIGNUP_WITHOUT_LINK=true
# label-studio start --username d@gmail.com --password <myPass>


LS_ARG="--port "${LS_PORT}" --password "${LS0_USER_PASS}
act() {

    case $* in
        a )
            echo "${LS_BIN} start --data-dir $LS1_DAT_DIR --username ${LS1_USER_NAME} "${LS_ARG}
            ;;
        b )
            echo "${LS_BIN} start --data-dir $LS2_DAT_DIR --username ${LS2_USER_NAME} "${LS_ARG}
            ;;
        h )
            echo "${LS_BIN} help"
            ;;
    esac

}

act $*

```


#### Spacy NER

- https://labelstud.io/blog/Evaluating-Named-Entity-Recognition-parsers-with-spaCy-and-Label-Studio.html
- 