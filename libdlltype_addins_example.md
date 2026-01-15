

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| » Нет разделов более высокого уровня « Пример регистрации библиотеки-добавления | Scroll |
| --- | --- |
  
Приведен фрагмент файла экспорта реестра (reg - файла). В данном примере testAddins - название папки библиотеки-добавления. Регистрационная информация добавляется в предопределенный раздел реестра AddIns

Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\ASCON\KOMPAS-3D\AddIns\testAddins]

"AutoConnect"=dword:00000000

"Path"="с:\\\КОМПСАС\\\libs\\\newApiRtw\\\teststep2.rtw"

"FriendlyName"="Test-Addins"

Значения флага AutoConnect = 0 не подключать 1 -подключать библиотеку на старте.

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |