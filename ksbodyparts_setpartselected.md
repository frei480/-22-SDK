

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейс частей тела (Интерфейсы ksBodyParts, IBodyParts) ](ksbodyparts.md) > [IBodyParts - методы ](ksbodyparts_methods.md) SetPartSelected - Установить для части тела с индексом признак включения | Scroll [ [ [ ](ksbodyparts_userbodypartschoice.md "К следующему разделу")](ksbodyparts_methods.md "На уровень выше")](ksbodyparts_setgreatpartsselected.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksbodyparts.md)

Синтаксис Automation:

BOOL SetPartSelected( long Index, BOOL Select );

Синтаксис COM:

BOOL SetPartSelected( long Index, BOOL Select );

Входные параметры:

| Index | \- индекс выбираемой части, |
| --- | --- |
| Select | \- признак включения в расчет; TRUE - включить, FALSE - выключить часть из расчета. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет изменить признак включения части тела с индексом.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |