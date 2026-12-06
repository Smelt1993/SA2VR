# SA2VR (Sonic Adventure 2: VR MOD)

<img width="1828" height="860" alt="SA2VR Project Logo" src="https://github.com/user-attachments/assets/a9709506-631d-460f-954a-3c5315f6da57" />

## О моде

**SA2VR** позволит пройти игру в объёмном, настоящем **VR 6DOF** режиме. Вы сможете физически заглядывать за спины героев, осматриваться на 360 градусов. Особенно это заметно в катсценах.

<table>
  <tr>
    <td><img width="400" height="225" alt="Shadow-Emerald" src="https://github.com/user-attachments/assets/0060124e-bad2-472b-a90e-43bd0b88a31a" /></td>
    <td><img width="400" height="225" alt="Sonic-Shadow-Encounter" src="https://github.com/user-attachments/assets/38a916d3-b93b-4006-82d3-8b73edb1b0d3" /></td>
  </tr>
  <tr>
    <td><img width="400" height="225" alt="Eggman-Entrance" src="https://github.com/user-attachments/assets/fc88671f-617f-4e34-a0a4-38a4dfb5519a" /></td>
    <td><img width="420" height="236" alt="Shadow-Closeup" src="https://github.com/user-attachments/assets/97468201-90f3-4273-8512-e5ffc0b69875" /></td>
  </tr>
</table>

В самом геймплее тоже всё хорошо, плоской gif не передать ощущение плавности и глубины изображения:

<img width="420" height="236" alt="Eggman-Tornado" src="https://github.com/user-attachments/assets/cd7fd513-b608-42ad-848b-d7ea1cc8196b" /><img width="420" height="236" alt="Knuckles-Relic" src="https://github.com/user-attachments/assets/a18b541d-1b59-4b94-8152-5990c951a6cf" />

В финальной версии мода V 1.0 будет добавлен опциональный режим вида от первого лица. Направление движения будет задаваться как крестовиной контроллера, так и вращением головы в VR шлеме. Я пока ещё тестирую все особенности управления, за всех основных и дополнительных персонажей игры, таких как Меха-Чао. Нужна ли реализация шутинга с рук (пистолеты или мечи) я пока не решил. Вы всегда можете оставить свои идеи в комментариях к проекту.

<img width="420" height="236" alt="Bridge-Run" src="https://github.com/user-attachments/assets/5ac47097-871f-4400-a4ba-95839ba21c77" /><img width="420" height="236" alt="Space-Rail" src="https://github.com/user-attachments/assets/1b9be221-9714-4d91-83d5-bad1a23834b9" />


### 🛠 Требования

Для работы мода необходимо установить [SA Mod Manager](https://github.com/X-Hax/SA-Mod-Manager).

При первом запуске установить загрузчик модов:

<img width="866" height="591" alt="image" src="https://github.com/user-attachments/assets/f806fc44-5ad3-4c96-b1c2-6cf536ebc443" />

Затем из архива извлеките папку Mods и остальное содержимое в папку с sonic2app.exe (пример: D:\Program Files (x86)\Steam\steamapps\common\Sonic Adventure 2 ) При перезагрузке SA Mod Manager наш мод появится в списке, его нужно будет вкл.

<img width="1162" height="536" alt="image" src="https://github.com/user-attachments/assets/2f4c2d95-48aa-433d-a9e3-def61c2975a5" />

<img width="862" height="592" alt="image" src="https://github.com/user-attachments/assets/2366ee82-234c-4c7f-aeb0-ee71344359aa" />

### РАЗРЕШЕНИЕ ЭКРАНА И МЕТОД ВЫВОДА!

Очень важно подобрать правильный метод вывода и размер экрана. Игра в окне без границ и минимум 4к разрешение задать для приемлемого качества изображения:

4K UHD — 3840 × 2160 (Мыло и лестницы)

5K — 5120 × 2880

6K — 6144 × 3456

8K UHD — 7680 × 4320 (Хорошее качество)

10K — 9600 × 5400 (Максимальное, которое действительно вижу)

12K — 11520 × 6480 (Риск крашей)

<img width="864" height="593" alt="image" src="https://github.com/user-attachments/assets/d6181ae2-a787-4454-8631-67fc338e70be" />


Я **не рекомендую** ставить более 10К, изображение едва ли станет чётче! С повышением разрешения растёт вероятность получить краш игры из-за проблем с памятью, DirecX 42 dll.
Мод тестировался на видеокарте RTX 4070 через Steam VR link. Обращаю внимание, движок игры не поддерживает более 60гц, нет смысла ставить шлему 90гц.

### АНТИВИРУС И d3d9.dll

Было отмечено, что защитник Windows может пытаться удалять d3d9.dll как вирус, это ложное срабатывание! Рекомендуется отключить антивирус или сделать папку игры исключением (белый список) 
Сам файл взят из официальной библиотеки dxvk и был проверен не один раз разными антивирусами.

### Спонсирование

Если Вы заинтересованы в появлении новых VR модов для других игр по Сонику, лучшим стимулом для меня будет ваша подписка на Boosty или прямое спонсирование потенциального мода.
https://boosty.to/project-s 
