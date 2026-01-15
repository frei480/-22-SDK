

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


| [Компиляция библиотек](compiling_libraries.md) Delphi Automation | Scroll [ [ [ ](compiling_visual_basic.md "К следующему разделу")](compiling_libraries.md "На уровень выше")](compiling_delphi.md "К предыдущему разделу") |
| --- | --- |
  
Подключите новую библиотеку (файл с расширением tlb). Для этого выполните следующие действия.

1.Вызовите команду Project — Import type library — Add. В Embarcadero RAD Studio XE2 и выше импорт выполняется командой Component — Import — Component — VCL for Delphi Win32.

2.Выберите файл kAPI5.tlb.

3.Выключите опцию Generate Component Wrapper.

4.Укажите путь к корневой папке размещения примеров Unit dir name.

5.Нажмите кнопку Create Unit.

6.Переименуйте полученный файл в KsTLB.pas и отредактируйте его первую строку.

7.Найдите строчку Application = KompasObject; и исправьте на ksApp = KompasObject; Это нужно, чтобы избежать конфликта с глобальной переменной Delphi Forms.Application.

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |