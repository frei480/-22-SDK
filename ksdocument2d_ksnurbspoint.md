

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Кривые Безье, NURBS, ломаные ](bt1730148.md) ksNurbsPoint - Создать узел NURBS | Scroll [ [ [ ](ksdocument2d_kspolyline.md "К следующему разделу")](bt1730148.md "На уровень выше")](ksdocument2d_ksnurbsknot.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [NurbsPoint](nurbspoint.md).

Синтаксис Automation:

long ksNurbsPoint (LPDISPATCH param);

Входной параметр:

| param | \- указатель на интерфейс [ksNurbsPointParam](ksnurbspointparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Создать очередной узел кривой NURBS. Узлы кривой определяются методами [ksDocument2D::ksPoint](ksdocument2d_kspoint.md) или [ksDocument2D::ksNurbsPoint](ksdocument2d_ksnurbspoint.md). Описание кривой завершается методом [ksDocument2D::ksEndObj](ksdocument2d_ksendobj.md), возвращающим указатель на созданную кривую.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |