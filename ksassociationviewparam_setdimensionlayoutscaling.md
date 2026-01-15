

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров формата и компоновки чертежа ](ce1717197.md) > [Интерфейс параметров ассоциативного вида (Интерфейс ksAssociationViewParam) ](ksassociationviewparam.md) > [ksAssociationViewParam - методы ](ksassociationviewparam_methods.md) SetDimensionLayoutScaling - Установить признак масштабирования аннотационных объектов вида | Scroll [ [ [ ](ksassociationviewparam_viewtype.md "К следующему разделу")](ksassociationviewparam_methods.md "На уровень выше")](ksassociationviewparam_init.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksassociationviewparam.md)

Синтаксис Automation:

BOOL SetDimensionLayoutScaling(BOOL scaling);

Входной параметр:

| scaling | TRUE | \- масштабировать аннотационные объекты вида, |
| --- | --- | --- |
| FALSE | \- не масштабировать объекты. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Используется только для изменения параметров вида [ksDocument2D::ksSetObjParam](ksdocument2d_kssetobjparam.md).

2\. Используется для всех видов, в том числе и для обычного (неассоциативного) вида.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |