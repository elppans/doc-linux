# Linux. Virt-Manager e QEmu, compactar qcow2

- **QEmu:**

Para compactar/reduzir o tamanho de um arquivo .qcow2, o comando mais comum é:
```bash
qemu-img convert -O qcow2 origem.qcow2 destino_compactado.qcow2
```

Para obter uma compressão melhor:
```bash
qemu-img convert -c -O qcow2 origem.qcow2 destino_compactado.qcow2
```
>-c = ativa compressão dos clusters  
>-O qcow2 = formato de saída QCOW2

Depois de validar que a VM abre corretamente com o novo arquivo:
```bash
mv vm.qcow2 vm_old.qcow2
```
```bash
mv vm_compactado.qcow2 vm.qcow2
```
Verificar o ganho de espaço
```bash
qemu-img info vm.qcow2 # Antes e depois
```
ou
```bash
ls -lh vm*.qcow2
```

---


## Virt manager:

Identificar o disco:
```bash
virsh domblklist NOME_DA_VM
```
Forma rápida:
>Para apenas remover espaço desperdiçado dentro do qcow2:
```bash
sudo virt-sparsify ubuntu22.04.qcow2 ubuntu22.04_compactado.qcow2
```
>Comando pertence ao pacote "guestfs-tools" (Ubuntu)

Ou em modo inplace:
```bash
sudo virt-sparsify --in-place ubuntu22.04.qcow2
```
