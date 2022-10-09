
- rc
- rc_name
- time_now 
  - time_now=$(date +"%m_%d_%Y_%M_%S")
- date date_str
  - emacs -nw $rc/os.sh
  - export date_str='+"%Y_%M_%S_%m_%d"'
  - echo ${date_str}
  - echo $(date ${date_str})
- date_val & date_str
  - export date_val='%Y%m%d_%H%S'
  - alias date_str='date +${date_val}'



# bashrc

- https://stackoverflow.com/questions/34340575/zsh-alias-with-parameter
- alias example='f() { echo Your arg was $1. };f'
- 




#### Loop


- https://www.cyberciti.biz/faq/bash-for-loop/
- https://www.cyberciti.biz/faq/bash-for-loop-array/




```
export rc="~/d2/s2/m6/rc/rc23"
export rc_list=( d23 ac gt ac_path jp pg air )
for name in ${rc_list[@]} ; do
    full=${rc}/${name}
    if [ -f ${full} ]; then
        echo "[ok]: $full"
        source $full
    else
        echo "[err]: $full"
    fi
done
```


# zshrc