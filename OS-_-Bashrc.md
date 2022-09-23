
- rc
- rc_name
- now 
- now=$(date +"%m_%d_%Y_%M_%S")
- 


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