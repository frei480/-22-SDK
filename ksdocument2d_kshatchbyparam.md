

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) ksHatchByParam - Создать штриховку с заданными параметрами | Scroll [ [ [ ](ksdocument2d_ksinitfilepreviewfunc.md "К следующему разделу")](ksdocument2d_methods.md "На уровень выше")](ksdocument2d_ksgetshelfpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksHatch](kshatch.md).

Синтаксис Automation:

long ksHatchByParam (LPDISPATCH param);

Входной параметр:

| param | \- указатель на интерфейс [ksHatchParam](kshatchparam.md). |
| --- | --- |
  
Возвращаемое значение:

| указатель на штриховку | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Объекты границы штриховки лежат во временной группе [ksHatchParam::boundaries](kshatchparam_boundaries.md). После выполнения метода [ksDocument2D::ksHatchByParam](ksdocument2d_kshatchbyparam.md) временная группа прекращает свое существование.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |