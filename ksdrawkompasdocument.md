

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) ksDrawKompasDocument - Показать КОМПАС-документ в виде слайда в окне | Scroll [ [ [ ](ksdrawkompasdocumentw.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](ksdrawbitmapex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksdrawkompasdocument_example.md)

Синтаксис:

int ksDrawKompasDocument ( void * HWindow, char * docFileName );

Входные параметры:

| HWindow | \- дескриптор окна просмотра, |
| --- | --- |
| docFileName | \- полное имя файла документа. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Действие функции распространяется также на фрагменты и модели из библиотек. При этом имя файла должно иметь вид "c:\gr\lib1.l3d|детали|литье|фланец",

где:

– c:\gr\lib1.l3d - имя файла библиотеки,

– |детали|литье| - разделы, подразделы внутри библиотеки,

– фланец - имя фрагмента или модели.

2\. При использовании Unicode следует использовать функцию [ksDrawKompasDocumentW](ksdrawkompasdocumentw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |