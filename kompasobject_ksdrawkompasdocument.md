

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksDrawKompasDocument - Отрисовать документ системы КОМПАС как слайд в присланном окне | Scroll [ [ [ ](kompasobject_drawkompasdocumentbyreference.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksdrawbitmapex2.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksDrawKompasDocument](ksdrawkompasdocument.md).

Синтаксис Automation:

long ksDrawKompasDocument (long HWindow,

BSTR docFileName);

Входные параметры:

| Hwindow | \- несущее окно, |
| --- | --- |
| docFileName | \- полное имя файла документа. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Действие метода распространяется также на фрагменты и модели из библиотек. При этом имя файла должно иметь вид "c:\gr\lib1.l3d|детали|литье|фланец",

где

•c:\gr\lib1.l3d - имя файла библиотеки,

•|детали|литье| - разделы, подразделы внутри библиотеки,

•фланец - имя фрагмента или модели.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |