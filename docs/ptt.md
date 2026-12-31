# SSTV Studio: radio, PTT

[English](#english) · [Français](#français) · [Deutsch](#deutsch) · [中文](#中文) · [Español](#español) · [Português](#português) · [Polski](#polski) · [Italiano](#italiano) · [Bahasa Indonesia](#bahasa-indonesia) · [עברית](#עברית) · [日本語](#日本語)

## English

**How to set up your radio and PTT**

1. Click `Settings`, then `Assistant` at the top right. The assistant also opens by itself the first time you start the program.
2. Under `3. The radio`, type part of your radio's name, for example 7300, and select it in the list.
3. Choose the `COM port` of your USB or CAT cable, and the same `Speed` as in your radio's menu.
4. `Transmit switching` is the PTT. Keep `Through the connection (CAT)`. If your interface keys the radio with RTS or DTR, choose that line instead.
5. Click `Test the connection`. You should see the frequency shown on your radio. This test never transmits.
6. Click `Save`, then turn off `Test mode` at the top of the main window. While it is on, nothing is sent to the radio.

<img src="ptt-en.png" width="480" alt="SSTV Studio">

**Make your first transmission at low power, and check that the radio returns to receive.**

**Special cases**

- **FlexRadio:** choose `FlexRadio, Kenwood (direct connection)` and the CAT port created by SmartSDR. PTT goes through CAT, there is nothing else to choose.
- **OmniRig (radio shared with other programs, Log4OM for example):** type omni instead of the radio's name, then choose OmniRig · Rig 1 or Rig 2. The COM port is set in OmniRig itself. Version 1.19 or 1.20 is needed; version 2 does not work.
- **Interface with RTS or DTR only, no CAT:** type RTS or DTR instead of the radio's name, then choose the COM port.
- **Interface with two COM ports, one for the radio and one for the PTT (microHAM for example):** choose your radio and its COM port, then the RTS or DTR line in `Transmit switching`, and the second port in `PTT port`.
- **No cable for PTT:** choose `My radio is not in the list: VOX` and turn on VOX on your radio. If the start of the picture is cut off, tick `VOX tones before the picture` in the settings.

**If it does not work**

- **The radio does not go to transmit:** check that `Test mode` is off and that the red button says `TRANSMIT`, not `TEST`.
- **The connection test fails:** check the COM port and the speed, and close any other program using the same port.
- **The radio transmits, but without power:** check the sound card chosen under `2. Sound`, the `Transmit level` in the settings, and that the radio takes its audio from USB or DATA.

## Français

**Régler la radio et le PTT**

1. Clique sur `Réglages`, puis sur `Assistant` en haut à droite. L'assistant s'ouvre aussi tout seul au premier démarrage.
2. Sous `3. La radio`, tape une partie du nom de ta radio, par exemple 7300, et choisis-la dans la liste.
3. Choisis le `Port COM` de ton câble USB ou CAT, et la même `Vitesse` que dans le menu de la radio.
4. `Passage en émission`, c'est le PTT. Garde `Par la liaison (CAT)`. Si ton interface commande la radio par RTS ou DTR, choisis plutôt cette ligne.
5. Clique sur `Tester la liaison`. Tu dois voir la fréquence affichée sur ta radio. Cet essai ne passe jamais en émission.
6. Clique sur `Enregistrer`, puis désactive `Mode test` en haut de la fenêtre principale. Tant qu'il est activé, rien ne part vers la radio.

<img src="ptt-fr.png" width="480" alt="SSTV Studio">

**Fais ta première émission à faible puissance, et vérifie que la radio revient en réception.**

**Cas particuliers**

- **FlexRadio :** choisis `FlexRadio, Kenwood (liaison directe)` et le port CAT créé par SmartSDR. Le PTT passe par le CAT, il n'y a rien d'autre à choisir.
- **OmniRig (radio partagée avec d'autres programmes, Log4OM par exemple) :** tape omni à la place du nom de la radio, puis choisis OmniRig · Rig 1 ou Rig 2. Le port COM se règle dans OmniRig. Il faut la version 1.19 ou 1.20 ; la version 2 ne fonctionne pas.
- **Interface RTS ou DTR seulement, sans CAT :** tape RTS ou DTR à la place du nom de la radio, puis choisis le port COM.
- **Interface avec deux ports COM, un pour la radio et un pour le PTT (microHAM par exemple) :** choisis ta radio et son port COM, puis la ligne RTS ou DTR dans `Passage en émission`, et le deuxième port dans `Port du PTT`.
- **Pas de câble pour le PTT :** choisis `Ma radio n'est pas dans la liste : VOX` et active le VOX de ta radio. Si le début de l'image est coupé, coche `Tonalités VOX avant l'image` dans les réglages.

**Si ça ne marche pas**

- **La radio ne passe pas en émission :** vérifie que `Mode test` est désactivé et que le bouton rouge affiche `ÉMETTRE`, pas `TESTER`.
- **Le test de liaison échoue :** vérifie le port COM et la vitesse, et ferme tout autre programme qui utilise le même port.
- **La radio passe en émission, mais sans puissance :** vérifie la carte son choisie sous `2. Le son`, le `Niveau d'émission` dans les réglages, et que la radio prend bien le son de l'entrée USB ou DATA.

## Deutsch

**Funkgerät und PTT einrichten**

1. Klicke auf `Einstellungen` und dann oben rechts auf `Assistent`. Beim ersten Programmstart öffnet sich der Assistent von selbst.
2. Gib unter `3. Das Funkgerät` einen Teil des Namens deines Funkgeräts ein, zum Beispiel 7300, und wähle es in der Liste aus.
3. Wähle den `COM-Port` deines USB- oder CAT-Kabels und unter `Geschwindigkeit` denselben Wert wie im Menü des Funkgeräts.
4. `Sendeumschaltung` ist die PTT. Lass `Über die Verbindung (CAT)` eingestellt. Wenn dein Interface das Funkgerät über RTS oder DTR tastet, wähle stattdessen diese Leitung.
5. Klicke auf `Verbindung testen`. Es sollte die Frequenz erscheinen, die dein Funkgerät anzeigt. Dieser Test sendet nie.
6. Klicke auf `Speichern` und schalte dann oben im Hauptfenster `Testmodus` aus. Solange er an ist, geht nichts zum Funkgerät.

<img src="ptt-de.png" width="480" alt="SSTV Studio">

**Sende beim ersten Mal mit kleiner Leistung und prüfe, ob das Funkgerät wieder auf Empfang geht.**

**Sonderfälle**

- **FlexRadio:** Wähle `FlexRadio, Kenwood (direkte Verbindung)` und den von SmartSDR angelegten CAT-Port. Die PTT läuft über CAT, mehr ist nicht einzustellen.
- **OmniRig (Funkgerät gemeinsam mit anderen Programmen, zum Beispiel Log4OM):** Gib statt des Gerätenamens omni ein und wähle dann OmniRig · Rig 1 oder Rig 2. Der COM-Port wird in OmniRig selbst eingestellt. Nötig ist Version 1.19 oder 1.20; Version 2 funktioniert nicht.
- **Interface nur mit RTS oder DTR, ohne CAT:** Gib statt des Gerätenamens RTS oder DTR ein und wähle dann den COM-Port.
- **Interface mit zwei COM-Ports, einer für das Funkgerät und einer für die PTT (zum Beispiel microHAM):** Wähle dein Funkgerät und seinen COM-Port, dann die RTS- oder DTR-Leitung unter `Sendeumschaltung` und den zweiten Port unter `PTT-Port`.
- **Kein Kabel für die PTT:** Wähle `Mein Funkgerät steht nicht in der Liste: VOX` und schalte die VOX am Funkgerät ein. Wenn der Bildanfang fehlt, aktiviere `VOX-Töne vor dem Bild` in den Einstellungen.

**Wenn es nicht funktioniert**

- **Das Funkgerät geht nicht auf Sendung:** Prüfe, ob `Testmodus` ausgeschaltet ist und auf der roten Schaltfläche `SENDEN` steht, nicht `TESTEN`.
- **Der Verbindungstest schlägt fehl:** Prüfe COM-Port und Geschwindigkeit und schließe andere Programme, die denselben Port verwenden.
- **Das Funkgerät sendet, aber ohne Leistung:** Prüfe die unter `2. Der Ton` gewählte Soundkarte, den `Sendepegel` in den Einstellungen und ob das Funkgerät den Ton von USB oder DATA nimmt.

## 中文

**设置电台和 PTT**

1. 点击 `设置`，再点击右上角的 `设置向导`。首次启动程序时，向导会自动打开。
2. 在 `3. 电台` 下输入电台名称的一部分，例如 7300，然后在列表中选择。
3. 选择 USB 或 CAT 线对应的 `COM 端口`，并将 `速率` 设为与电台菜单中相同的数值。
4. `发射控制` 就是 PTT。请保留 `通过连接（CAT）`。如果您的接口通过 RTS 或 DTR 控制发射，请改选相应的线。
5. 点击 `测试连接`。应显示与电台上相同的频率。此测试绝不会发射。
6. 点击 `保存`，然后在主窗口顶部关闭 `测试模式`。该模式开启时，不会向电台发送任何信号。

<img src="ptt-zh.png" width="480" alt="SSTV Studio">

**首次发射请使用小功率，并确认电台能恢复到接收状态。**

**特殊情况**

- **FlexRadio：** 选择 `FlexRadio、Kenwood（直接连接）` 和 SmartSDR 创建的 CAT 端口。PTT 通过 CAT 控制，无需其他设置。
- **OmniRig（与其他程序共用电台，例如 Log4OM）：** 在电台名称处输入 omni，然后选择 OmniRig · Rig 1 或 Rig 2。COM 端口在 OmniRig 中设置。需要 1.19 或 1.20 版本；2 版无法使用。
- **接口只有 RTS 或 DTR，没有 CAT：** 在电台名称处输入 RTS 或 DTR，然后选择 COM 端口。
- **接口有两个 COM 端口，一个用于电台，一个用于 PTT（例如 microHAM）：** 选择您的电台及其 COM 端口，然后在 `发射控制` 中选择 RTS 或 DTR 线，并在 `PTT 端口` 中选择第二个端口。
- **没有 PTT 连接线：** 选择 `列表中没有我的电台：VOX`，并打开电台的 VOX。如果图片开头被截掉，请在设置中勾选 `在图片前发送 VOX 单音`。

**如果无法正常工作**

- **电台不进入发射状态：** 确认 `测试模式` 已关闭，并且红色按钮显示的是 `发射`，而不是 `测试`。
- **连接测试失败：** 检查 COM 端口和速率，并关闭占用同一端口的其他程序。
- **电台已发射但没有功率：** 检查 `2. 声音` 下选择的声卡、设置中的 `发射电平`，并确认电台的音频输入为 USB 或 DATA。

## Español

**Configurar la radio y el PTT**

1. Haz clic en `Ajustes` y luego en `Asistente`, arriba a la derecha. El asistente también se abre solo la primera vez que inicias el programa.
2. En `3. La radio`, escribe parte del nombre de tu radio, por ejemplo 7300, y elígela en la lista.
3. Elige el `Puerto COM` de tu cable USB o CAT y la misma `Velocidad` que en el menú de la radio.
4. `Paso a transmisión` es el PTT. Deja `Por la conexión (CAT)`. Si tu interfaz activa la radio por RTS o DTR, elige esa línea.
5. Haz clic en `Probar la conexión`. Debes ver la frecuencia que muestra tu radio. Esta prueba nunca transmite.
6. Haz clic en `Guardar` y desactiva `Modo de prueba` en la parte superior de la ventana principal. Mientras está activado, no se envía nada a la radio.

<img src="ptt-es.png" width="480" alt="SSTV Studio">

**Haz tu primera transmisión con poca potencia y comprueba que la radio vuelve a recepción.**

**Casos particulares**

- **FlexRadio:** elige `FlexRadio, Kenwood (conexión directa)` y el puerto CAT creado por SmartSDR. El PTT va por CAT, no hay nada más que elegir.
- **OmniRig (radio compartida con otros programas, por ejemplo Log4OM):** escribe omni en lugar del nombre de la radio y elige OmniRig · Rig 1 o Rig 2. El puerto COM se configura en el propio OmniRig. Se necesita la versión 1.19 o 1.20; la versión 2 no funciona.
- **Interfaz solo con RTS o DTR, sin CAT:** escribe RTS o DTR en lugar del nombre de la radio y elige el puerto COM.
- **Interfaz con dos puertos COM, uno para la radio y otro para el PTT (por ejemplo microHAM):** elige tu radio y su puerto COM, después la línea RTS o DTR en `Paso a transmisión` y el segundo puerto en `Puerto del PTT`.
- **Sin cable para el PTT:** elige `Mi radio no está en la lista: VOX` y activa el VOX de tu radio. Si se corta el principio de la imagen, marca `Tonos VOX antes de la imagen` en los ajustes.

**Si no funciona**

- **La radio no pasa a transmisión:** comprueba que `Modo de prueba` está desactivado y que el botón rojo dice `TRANSMITIR`, no `PROBAR`.
- **Falla la prueba de conexión:** comprueba el puerto COM y la velocidad, y cierra cualquier otro programa que use el mismo puerto.
- **La radio transmite, pero sin potencia:** comprueba la tarjeta de sonido elegida en `2. El sonido`, el `Nivel de transmisión` en los ajustes y que la radio toma el audio de USB o DATA.

## Português

**Configurar o rádio e o PTT**

1. Clique em `Ajustes` e depois em `Assistente`, no canto superior direito. O assistente também abre sozinho na primeira vez que você inicia o programa.
2. Em `3. O rádio`, digite parte do nome do seu rádio, por exemplo 7300, e selecione-o na lista.
3. Escolha a `Porta COM` do seu cabo USB ou CAT e a mesma `Velocidade` do menu do rádio.
4. `Passagem a transmissão` é o PTT. Mantenha `Pela conexão (CAT)`. Se a sua interface aciona o rádio por RTS ou DTR, escolha essa linha.
5. Clique em `Testar a conexão`. Deve aparecer a frequência mostrada no seu rádio. Este teste nunca transmite.
6. Clique em `Salvar` e desative `Modo de teste` no alto da janela principal. Enquanto ele está ativado, nada é enviado ao rádio.

<img src="ptt-pt.png" width="480" alt="SSTV Studio">

**Faça a primeira transmissão com baixa potência e verifique se o rádio volta à recepção.**

**Casos especiais**

- **FlexRadio:** escolha `FlexRadio, Kenwood (conexão direta)` e a porta CAT criada pelo SmartSDR. O PTT vai pelo CAT, não há mais nada a escolher.
- **OmniRig (rádio compartilhado com outros programas, Log4OM por exemplo):** digite omni no lugar do nome do rádio e escolha OmniRig · Rig 1 ou Rig 2. A porta COM é configurada no próprio OmniRig. É necessária a versão 1.19 ou 1.20; a versão 2 não funciona.
- **Interface só com RTS ou DTR, sem CAT:** digite RTS ou DTR no lugar do nome do rádio e escolha a porta COM.
- **Interface com duas portas COM, uma para o rádio e outra para o PTT (microHAM, por exemplo):** escolha o seu rádio e a porta COM dele, depois a linha RTS ou DTR em `Passagem a transmissão` e a segunda porta em `Porta do PTT`.
- **Sem cabo para o PTT:** escolha `Meu rádio não está na lista: VOX` e ative o VOX do rádio. Se o início da imagem for cortado, marque `Tons VOX antes da imagem` nos ajustes.

**Se não funcionar**

- **O rádio não passa para transmissão:** verifique se `Modo de teste` está desativado e se o botão vermelho mostra `TRANSMITIR`, e não `TESTAR`.
- **O teste de conexão falha:** verifique a porta COM e a velocidade e feche qualquer outro programa que use a mesma porta.
- **O rádio transmite, mas sem potência:** verifique a placa de som escolhida em `2. O som`, o `Nível de transmissão` nos ajustes e se o rádio usa o áudio de USB ou DATA.

## Polski

**Jak ustawić radio i PTT**

1. Kliknij `Ustawienia`, a potem `Asystent` w prawym górnym rogu. Przy pierwszym uruchomieniu programu asystent otwiera się sam.
2. W części `3. Radio` wpisz fragment nazwy swojego radia, na przykład 7300, i wybierz je z listy.
3. Wybierz `Port COM` kabla USB lub CAT i taką samą wartość `Prędkość` jak w menu radia.
4. `Włączanie nadawania` to PTT. Pozostaw `Przez połączenie (CAT)`. Jeśli twój interfejs włącza nadawanie przez RTS lub DTR, wybierz tę linię.
5. Kliknij `Testuj połączenie`. Powinna pojawić się częstotliwość wyświetlana na radiu. Ten test nigdy nie włącza nadawania.
6. Kliknij `Zapisz`, a potem wyłącz `Tryb testowy` u góry głównego okna. Dopóki jest włączony, nic nie jest wysyłane do radia.

<img src="ptt-pl.png" width="480" alt="SSTV Studio">

**Pierwszą transmisję wykonaj z małą mocą i sprawdź, czy radio wraca na odbiór.**

**Przypadki szczególne**

- **FlexRadio:** wybierz `FlexRadio, Kenwood (połączenie bezpośrednie)` i port CAT utworzony przez SmartSDR. PTT działa przez CAT, nie trzeba wybierać nic więcej.
- **OmniRig (radio współdzielone z innymi programami, na przykład Log4OM):** wpisz omni zamiast nazwy radia, a potem wybierz OmniRig · Rig 1 lub Rig 2. Port COM ustawia się w samym OmniRig. Potrzebna jest wersja 1.19 lub 1.20; wersja 2 nie działa.
- **Interfejs tylko z RTS lub DTR, bez CAT:** zamiast nazwy radia wpisz RTS lub DTR, a potem wybierz port COM.
- **Interfejs z dwoma portami COM, jeden dla radia, drugi dla PTT (na przykład microHAM):** wybierz swoje radio i jego port COM, potem linię RTS lub DTR w polu `Włączanie nadawania`, a drugi port w polu `Port PTT`.
- **Brak kabla do PTT:** wybierz `Mojego radia nie ma na liście: VOX` i włącz VOX w radiu. Jeśli początek obrazu jest ucięty, zaznacz `Tony VOX przed obrazem` w ustawieniach.

**Jeśli to nie działa**

- **Radio nie przechodzi na nadawanie:** sprawdź, czy `Tryb testowy` jest wyłączony, a na czerwonym przycisku jest napis `NADAJ`, a nie `TESTUJ`.
- **Test połączenia się nie udaje:** sprawdź port COM i prędkość oraz zamknij inne programy używające tego samego portu.
- **Radio nadaje, ale bez mocy:** sprawdź kartę dźwiękową wybraną w części `2. Dźwięk`, `Poziom nadawania` w ustawieniach oraz czy radio pobiera dźwięk z wejścia USB lub DATA.

## Italiano

**Configurare la radio e il PTT**

1. Fai clic su `Impostazioni`, poi su `Assistente` in alto a destra. L'assistente si apre anche da solo al primo avvio del programma.
2. In `3. La radio`, scrivi una parte del nome della tua radio, per esempio 7300, e selezionala nell'elenco.
3. Scegli la `Porta COM` del tuo cavo USB o CAT e la stessa `Velocità` impostata nel menu della radio.
4. `Passaggio in trasmissione` è il PTT. Lascia `Tramite il collegamento (CAT)`. Se la tua interfaccia comanda la radio con RTS o DTR, scegli invece quella linea.
5. Fai clic su `Prova il collegamento`. Deve apparire la frequenza mostrata sulla radio. Questa prova non trasmette mai.
6. Fai clic su `Salva`, poi disattiva `Modo prova` in alto nella finestra principale. Finché è attivo, niente arriva alla radio.

<img src="ptt-it.png" width="480" alt="SSTV Studio">

**Fai la prima trasmissione a bassa potenza e controlla che la radio torni in ricezione.**

**Casi particolari**

- **FlexRadio:** scegli `FlexRadio, Kenwood (collegamento diretto)` e la porta CAT creata da SmartSDR. Il PTT passa dal CAT, non c'è altro da scegliere.
- **OmniRig (radio condivisa con altri programmi, per esempio Log4OM):** scrivi omni al posto del nome della radio, poi scegli OmniRig · Rig 1 o Rig 2. La porta COM si imposta in OmniRig. Serve la versione 1.19 o 1.20; la versione 2 non funziona.
- **Interfaccia solo con RTS o DTR, senza CAT:** scrivi RTS o DTR al posto del nome della radio, poi scegli la porta COM.
- **Interfaccia con due porte COM, una per la radio e una per il PTT (per esempio microHAM):** scegli la tua radio e la sua porta COM, poi la linea RTS o DTR in `Passaggio in trasmissione` e la seconda porta in `Porta del PTT`.
- **Nessun cavo per il PTT:** scegli `La mia radio non è nell'elenco: VOX` e attiva il VOX della radio. Se l'inizio dell'immagine viene tagliato, spunta `Toni VOX prima dell'immagine` nelle impostazioni.

**Se non funziona**

- **La radio non passa in trasmissione:** controlla che `Modo prova` sia disattivato e che il pulsante rosso mostri `TRASMETTI`, non `PROVA`.
- **La prova di collegamento non riesce:** controlla la porta COM e la velocità, e chiudi ogni altro programma che usa la stessa porta.
- **La radio trasmette, ma senza potenza:** controlla la scheda audio scelta in `2. L'audio`, il `Livello di trasmissione` nelle impostazioni, e che la radio prenda l'audio da USB o DATA.

## Bahasa Indonesia

**Mengatur radio dan PTT**

1. Klik `Setelan`, lalu `Asisten` di kanan atas. Asisten juga terbuka sendiri saat program pertama kali dijalankan.
2. Di bawah `3. Radio`, ketik sebagian nama radio Anda, misalnya 7300, lalu pilih dari daftar.
3. Pilih `Port COM` kabel USB atau CAT Anda, dan `Kecepatan` yang sama dengan di menu radio.
4. `Pengalihan pancar` adalah PTT. Biarkan `Lewat koneksi (CAT)`. Jika antarmuka Anda mengaktifkan radio lewat RTS atau DTR, pilih jalur tersebut.
5. Klik `Uji koneksi`. Frekuensi yang tampil di radio Anda akan muncul. Uji ini tidak pernah memancar.
6. Klik `Simpan`, lalu matikan `Mode uji` di bagian atas jendela utama. Selama mode ini aktif, tidak ada yang dikirim ke radio.

<img src="ptt-id.png" width="480" alt="SSTV Studio">

**Lakukan pancaran pertama dengan daya rendah, dan pastikan radio kembali ke penerimaan.**

**Kasus khusus**

- **FlexRadio:** pilih `FlexRadio, Kenwood (koneksi langsung)` dan port CAT yang dibuat oleh SmartSDR. PTT lewat CAT, tidak ada lagi yang perlu dipilih.
- **OmniRig (radio dipakai bersama program lain, misalnya Log4OM):** ketik omni sebagai ganti nama radio, lalu pilih OmniRig · Rig 1 atau Rig 2. Port COM diatur di OmniRig sendiri. Diperlukan versi 1.19 atau 1.20; versi 2 tidak berfungsi.
- **Antarmuka hanya dengan RTS atau DTR, tanpa CAT:** ketik RTS atau DTR sebagai pengganti nama radio, lalu pilih port COM.
- **Antarmuka dengan dua port COM, satu untuk radio dan satu untuk PTT (misalnya microHAM):** pilih radio Anda dan port COM-nya, lalu jalur RTS atau DTR di `Pengalihan pancar`, dan port kedua di `Port PTT`.
- **Tanpa kabel untuk PTT:** pilih `Radio saya tidak ada di daftar: VOX` dan aktifkan VOX di radio Anda. Jika awal gambar terpotong, centang `Nada VOX sebelum gambar` di setelan.

**Jika tidak berfungsi**

- **Radio tidak memancar:** pastikan `Mode uji` mati dan tombol merah bertuliskan `PANCARKAN`, bukan `UJI`.
- **Uji koneksi gagal:** periksa port COM dan kecepatannya, lalu tutup program lain yang memakai port yang sama.
- **Radio memancar, tetapi tanpa daya:** periksa kartu suara yang dipilih di `2. Suara`, `Level pancar` di setelan, dan pastikan radio mengambil audio dari USB atau DATA.

## עברית

<div dir="rtl">

**הגדרת מכשיר הקשר וה-PTT**

1. יש ללחוץ על `הגדרות` ואז על `אשף` בפינה השמאלית העליונה. האשף נפתח גם מעצמו בהפעלה הראשונה של התוכנה.
2. תחת `3. מכשיר הקשר` יש להקליד חלק משם המכשיר, למשל 7300, ולבחור אותו ברשימה.
3. יש לבחור את `יציאת COM` של כבל ה-USB או ה-CAT, ואת אותה `מהירות` כמו בתפריט המכשיר.
4. `מעבר לשידור` הוא ה-PTT. יש להשאיר `דרך החיבור (CAT)`. אם הממשק מפעיל את המכשיר דרך RTS או DTR, יש לבחור את הקו הזה.
5. יש ללחוץ על `בדיקת החיבור`. אמור להופיע התדר המוצג במכשיר. בדיקה זו לעולם לא משדרת.
6. יש ללחוץ על `שמירה` ואז לכבות את `מצב בדיקה` בחלק העליון של החלון הראשי. כל עוד הוא פעיל, שום דבר לא נשלח למכשיר.

<img src="ptt-he.png" width="480" alt="SSTV Studio">

**את השידור הראשון יש לבצע בהספק נמוך, ולוודא שהמכשיר חוזר לקליטה.**

**מקרים מיוחדים**

- **מכשיר FlexRadio:** יש לבחור `FlexRadio, Kenwood (חיבור ישיר)` ואת יציאת ה-CAT שיצר SmartSDR. ה-PTT עובר דרך ה-CAT, ואין עוד מה לבחור.
- **OmniRig (מכשיר משותף עם תוכנות אחרות, למשל Log4OM):** יש להקליד omni במקום שם המכשיר, ואז לבחור OmniRig · Rig 1 או Rig 2. יציאת ה-COM מוגדרת ב-OmniRig עצמו. נדרשת גרסה 1.19 או 1.20; גרסה 2 אינה עובדת.
- **ממשק עם RTS או DTR בלבד, ללא CAT:** יש להקליד RTS או DTR במקום שם המכשיר, ואז לבחור את יציאת ה-COM.
- **ממשק עם שתי יציאות COM, אחת למכשיר ואחת ל-PTT (למשל microHAM):** יש לבחור את המכשיר ואת יציאת ה-COM שלו, אחר כך את קו RTS או DTR תחת `מעבר לשידור`, ואת היציאה השנייה תחת `יציאת PTT`.
- **ללא כבל ל-PTT:** יש לבחור `המכשיר שלי לא ברשימה: VOX` ולהפעיל VOX במכשיר. אם תחילת התמונה נחתכת, יש לסמן `צלילי VOX לפני התמונה` בהגדרות.

**אם זה לא עובד**

- **המכשיר לא עובר לשידור:** יש לבדוק ש`מצב בדיקה` כבוי ושהכפתור האדום מציג `שדר` ולא `בדוק`.
- **בדיקת החיבור נכשלת:** יש לבדוק את יציאת ה-COM ואת המהירות, ולסגור כל תוכנה אחרת שמשתמשת באותה יציאה.
- **המכשיר משדר, אך ללא הספק:** יש לבדוק את כרטיס הקול שנבחר תחת `2. האודיו`, את `עוצמת שידור` בהגדרות, ושהמכשיר מקבל את האודיו מ-USB או DATA.

</div>

## 日本語

**無線機と PTT の設定**

1. `設定` をクリックし、右上の `設定ガイド` をクリックします。初めて起動したときは自動で開きます。
2. `3. 無線機` で、無線機名の一部（例：7300）を入力し、リストから選びます。
3. USB または CAT ケーブルの `COM ポート` を選び、`速度` を無線機のメニューと同じ値にします。
4. `送信切り替え` が PTT の設定です。通常は `接続経由（CAT）` のままにします。RTS または DTR で送信に切り替えるインターフェースの場合は、その信号線を選びます。
5. `接続テスト` をクリックします。無線機と同じ周波数が表示されれば成功です。このテストで送信されることはありません。
6. `保存` をクリックし、メイン画面上部の `テストモード` をオフにします。オンの間は、無線機には何も送られません。

<img src="ptt-ja.png" width="480" alt="SSTV Studio">

**最初の送信は小さい出力で行い、無線機が受信に戻ることを確認してください。**

**特別な場合**

- **FlexRadio：** `FlexRadio、Kenwood（直接接続）` と、SmartSDR が作成した CAT ポートを選びます。PTT は CAT 経由なので、ほかの設定は不要です。
- **OmniRig（Log4OM など、ほかのソフトと無線機を共有）：** 無線機名の代わりに omni と入力し、OmniRig · Rig 1 または Rig 2 を選びます。COM ポートは OmniRig 側で設定します。バージョン 1.19 または 1.20 が必要です。バージョン 2 では動作しません。
- **CAT がなく RTS または DTR だけのインターフェース：** 無線機名の代わりに RTS または DTR と入力し、COM ポートを選びます。
- **無線機用と PTT 用の 2 つの COM ポートがあるインターフェース（microHAM など）：** 無線機とその COM ポートを選び、`送信切り替え` で RTS または DTR の信号線を、`PTT ポート` で 2 つ目のポートを選びます。
- **PTT 用のケーブルがない場合：** `リストにない無線機：VOX` を選び、無線機の VOX をオンにします。画像の先頭が欠ける場合は、設定で `画像の前に VOX トーンを送る` にチェックを入れます。

**うまくいかないとき**

- **無線機が送信にならない：** `テストモード` がオフで、赤いボタンの表示が `テスト` ではなく `送信` になっていることを確認します。
- **接続テストに失敗する：** COM ポートと速度を確認し、同じポートを使っているほかのプログラムを閉じます。
- **送信になるが出力が出ない：** `2. 音声` で選んだサウンドカード、設定の `送信レベル`、無線機の音声入力が USB または DATA になっていることを確認します。
