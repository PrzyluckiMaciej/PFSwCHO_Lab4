# Polecenie do wygenerowania pierwszej wersji manifestu:
```
kubectl run loop --image=busybox:1.36.1 --dry-run=client -o yaml -- bin/sh -c "for i in $(seq 1 5); do echo \"$i - A piece of cake !\"; done" > loop_v1.yaml
```
## Pierwsza wersja manifestu:
```
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: loop
  name: loop
spec:
  containers:
  - args:
    - bin/sh
    - -c
    - for i in $(seq 1 5); do echo "$i - A piece of cake !"; done
    image: busybox:1.36.1
    name: loop
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```

## Logi z poda:
```
1 - A piece of cake !
2 - A piece of cake !
3 - A piece of cake !
4 - A piece of cake !
5 - A piece of cake !
```

Pod po wykonaniu pięciu iteracji pętli kończy działanie ze statusem "Completed".

# Polecenie do wygenerowania drugiej wersji manifestu:
```
kubectl run loop --image=busybox:1.36.1 --dry-run=client -o yaml -- bin/sh -c "while true; do for i in $(seq 1 5); do echo \"$i - A piece of cake !\"; done; done" > loop_v2.yaml
```

## Druga wersja manifestu:
```
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: loop
  name: loop
spec:
  containers:
  - args:
    - bin/sh
    - -c
    - while true; do for i in $(seq 1 5); do echo "$i - A piece of cake !"; done;
      done
    image: busybox:1.36.1
    name: loop
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```

W celu utrzymania poda w stanie "Running" można poszłużyć się pętlą nieskończoną. Sekwencja pięciu komunikatów "A piece of cake" będzie powtarzała się nieskończenie wiele razy, w wyniku czego zadanie przydzielone podowi nigdy się nie zakończy. 
