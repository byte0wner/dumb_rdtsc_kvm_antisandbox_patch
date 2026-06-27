# dumb_rdtsc_kvm_antisandbox_patch
patch for some malware anti-vm rdtsc checks

супер простой патч для базовых малварных проверок `rdtsc + cpuid` (и не только `cpuid`, любая инструкция которая вызывает `VM_EXIT`)

короче хуярить патч сюда `/arch/x86/kvm/vmx/vmx.c`

```
качаем сурсы и переходим в linux-source-x.xx
применям патч
make M=arch/x86/kvm modules
sudo rmmod kvm_intel kvm_amd kvm
sudo insmod arch/x86/kvm/kvm.ko
sudo insmod arch/x86/kvm/kvm-intel.ko
```


1. выставляем бит `CPU_BASED_RDTSC_EXITING` в единичку, чтобы rdtsc триггерило `VM_EXIT` и мы могли обрабатывать эту инструкцию

2. в хендлеры `VM_EXIT` добавляем `EXIT_REASON_RDTSC` и указываем функцию которая будет обрабатывать `rdtsc` - `handle_rdtsc`

3. `handle_rdtsc`:

- если вызывается не из юзермода, то отдаем оригинальный `rdtsc()` (т.к. нормально виртуалка у вас просто не стартанет на этапе загрузки биоса, а там всегда `cpl < 3`)

- если вызывается из юзермода, то определяем `last_usermod_rdtsc` и с каждым `rdtsc` тупо инкрементим на любое значение (здесь у меня 30) в итоге вся разница между `rdtsc -> cpuid -> rdtsc` будет 30 тактов 

