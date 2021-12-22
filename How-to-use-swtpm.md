# start tpm

```
./src/swtpm/.libs/swtpm socket --tpmstate dir=/tmp/myvtpm --tpm2 --ctrl type=tcp,port=2322 --server type=tcp,port=2321 --log level=20 --flags startup-clear
```

```
export LD_LIBRARY_PATH=/home/luxy/code/tpm/local/lib/

tpm2_startup -c
```

# clear-linux vtpm device

kernel mod TIS not enable

ref ```https://github.com/clearlinux/distribution/issues/1179```

major 10 minor 224 ls /dev/tpm0 
```
mknod /dev/tpm0 c 10 224
```
