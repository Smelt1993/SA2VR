# SA2VR (Sonic Adventure 2: VR MOD)

Русский · [English](README.en.md)

<img width="1828" height="860" alt="SA2VR Project Logo" src="https://github.com/user-attachments/assets/f8833cb4-ccfe-4e3e-a41e-5dc3832a881c" />





## О моде

**SA2VR** позволит пройти игру в объёмном, настоящем **VR 6DOF** режиме. Вы сможете физически заглядывать за спины героев и осматриваться на 360 градусов. Особенно это заметно в катсценах.

<table>
  <tr>
    <td><img width="400" height="225" alt="Shadow-Emerald" src="https://github.com/user-attachments/assets/0060124e-bad2-472b-a90e-43bd0b88a31a" /></td>
    <td><img width="400" height="225" alt="Sonic-Shadow-Encounter" src="https://github.com/user-attachments/assets/38a916d3-b93b-4006-82d3-8b73edb1b0d3" /></td>
  </tr>
  <tr>
    <td><img width="400" height="225" alt="Eggman-Entrance" src="https://github.com/user-attachments/assets/fc88671f-617f-4e34-a0a4-38a4dfb5519a" /></td>
    <td><img width="400" height="225" alt="Shadow-Closeup" src="https://github.com/user-attachments/assets/97468201-90f3-4273-8512-e5ffc0b69875" /></td>
  </tr>
</table>

В самом геймплее тоже всё хорошо. Плоская GIF не передаёт ощущения плавности и глубины изображения:

<table>
  <tr>
    <td><img width="400" height="225" alt="Eggman-Tornado" src="https://github.com/user-attachments/assets/cd7fd513-b608-42ad-848b-d7ea1cc8196b" /></td>
    <td><img width="400" height="225" alt="Knuckles-Relic" src="https://github.com/user-attachments/assets/a18b541d-1b59-4b94-8152-5990c951a6cf" /></td>
  </tr>
</table>

В версии 1.0 планируется добавить опциональный режим от первого лица. Направление движения можно будет задавать крестовиной контроллера или поворотом головы в VR-шлеме. Я пока тестирую управление всеми основными и дополнительными персонажами, включая Меха-Чао. Пока не решил, нужна ли стрельба из рук — например, из пистолетов — и атаки мечом. Свои идеи можно оставлять в комментариях к проекту.

<table>
  <tr>
    <td><img width="400" height="225" alt="Bridge-Run" src="https://github.com/user-attachments/assets/5ac47097-871f-4400-a4ba-95839ba21c77" /></td>
    <td><img width="400" height="225" alt="Space-Rail" src="https://github.com/user-attachments/assets/1b9be221-9714-4d91-83d5-bad1a23834b9" /></td>
  </tr>
</table>

### 🛠 Требования

Для работы мода необходимо установить [SA Mod Manager](https://github.com/X-Hax/SA-Mod-Manager).

При первом запуске установите загрузчик модов:

<img width="866" height="591" alt="image" src="https://github.com/user-attachments/assets/f806fc44-5ad3-4c96-b1c2-6cf536ebc443" />

Извлеките из архива папку Mods и остальные файлы в папку с sonic2app.exe (например, D:\Program Files (x86)\Steam\steamapps\common\Sonic Adventure 2). После перезапуска SA Mod Manager мод появится в списке. Включите его.

<img width="1162" height="536" alt="image" src="https://github.com/user-attachments/assets/2f4c2d95-48aa-433d-a9e3-def61c2975a5" />

<img width="862" height="592" alt="image" src="https://github.com/user-attachments/assets/2366ee82-234c-4c7f-aeb0-ee71344359aa" />

### Разрешение экрана и режим вывода

Для приемлемого качества изображения выберите оконный режим без рамки и установите разрешение не ниже 4K.

| Разрешение | Размер | Примечание |
| --- | --- | --- |
| 4K UHD | 3840 × 2160 | Заметны размытие и ступенчатые края |
| 5K | 5120 × 2880 | — |
| 6K | 6144 × 3456 | — |
| 8K UHD | 7680 × 4320 | Хорошее качество |
| 10K | 9600 × 5400 | Максимальное разрешение, на котором заметна разница |
| 12K | 11520 × 6480 | Возможен вылет игры |

<img width="864" height="593" alt="image" src="https://github.com/user-attachments/assets/d6181ae2-a787-4454-8631-67fc338e70be" />

Я **не рекомендую** устанавливать разрешение выше 10K: изображение вряд ли станет заметно чётче. При дальнейшем увеличении разрешения растёт риск вылета игры из-за проблем с памятью, DirecX 42 dll.

Мод тестировался на видеокарте RTX 4070 с использованием Steam Link для VR. Движок игры не поддерживает частоту выше 60 Гц, поэтому установка 90 Гц в шлеме не даст прироста.

### Антивирус и d3d9.dll

Защитник Windows может удалять d3d9.dll, принимая её за вирус. Это ложное срабатывание. Добавьте папку игры в исключения антивируса (белый список).

Файл взят из официальной библиотеки DXVK и проверен несколькими антивирусами.

### Спонсирование

Если вы хотите поддержать появление VR-модов для других игр серии Sonic, подписка или пожертвование на Boosty поможет разработке следующего мода.

<a href="https://boosty.to/project-s"><img width="300" alt="Boosty — поддержать проект" src="assets/boosty-logo.svg" /></a>
