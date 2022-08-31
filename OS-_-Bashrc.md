
- rc
- rc_name




# bashrc

- https://stackoverflow.com/questions/34340575/zsh-alias-with-parameter
- alias example='f() { echo Your arg was $1. };f'
- 




#### Loop


- https://www.cyberciti.biz/faq/bash-for-loop/
- https://www.cyberciti.biz/faq/bash-for-loop-array/


```
export rc=~/d2/s2/w2/rc
export rc_list=( og_neo.sh og.sh d_gt.sh d_ac.sh d_jdk.sh d_ls.sh )
for rc_name in ${rc_list[@]} ; do
    tmp=${rc}/${rc_name}
    echo ${tmp}
    if [ -f ${tmp} ]; then
        echo "sourcing $tmp"
        source ${tmp}
    fi
done

```


# zshrc