# Wydajność i diagnostyka lagów

## Sprawdzenie

```sh
hwde perf                          # sterownik GPU, renderer, CPU przez 5 s
cat ~/.cache/hwde/session.log
```

* „BRAK węzła renderD” albo sterownik `simpledrm`: nie działa sterownik karty (sprawdź firmware, `nomodeset` w linii jądra).
* Maszyna wirtualna: włącz akcelerację 3D (virt-manager: virtio + 3D; VirtualBox: VMSVGA + 3D).
* Wymuszenie renderera: `HWDE_RENDERER=pixman` (programowy) albo `gles2` w `/etc/environment`.

## Zasady dla kodu powłoki

* Tło rysuje `swaybg`; powłoka nie maluje całego ekranu (wyjątek: brak `swaybg`).
* Polecenia w pętli panelu uruchamia `hw_run_bg` - nigdy synchronicznie.
* `gui` pomija klatkę identyczną z poprzednią.

Poprawki w `gui` działają dopiero po ich wypchnięciu do https://github.com/bit-io/gui (stamtąd pobiera je `bit`).
