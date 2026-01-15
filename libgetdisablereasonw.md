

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа DLL ](cr92212.md) > [Пример простейшей программы в среде VC++, оформленной в виде библиотеки КОМПАС ](simple_sample.md) > [Функции ](cr71826.md) LibGetDisableReasonW - Причина недоступности команды. Unicode | Scroll [ [ [ ](libraryname.md "К следующему разделу")](cr71826.md "На уровень выше")](libgetdisablereason.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис

wchar_t * WINAPI LibGetDisableReasonW( unsigned int comm );

Входные параметры:

| comm | \- номер команды. |
| --- | --- |
  
Возвращаемое значение:

|  | \- Строка пояснение с причиной недоступности команды. |
| --- | --- |
|  | \- Строка удаляется функцией SysFreeString |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |