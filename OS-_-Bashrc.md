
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

- f(){echo $funcstack[1];}
- in bash 
  - $funcname[0]

```
# Print the name of the function calling me
function func_name () {
  if [[ -n $BASH_VERSION ]]; then
    printf "%s\n" "${FUNCNAME[1]}"
  else  # zsh
    # Use offset:length as array indexing may start at 1 or 0
    printf "%s\n" "${funcstack[@]:1:1}"
  fi
}
```