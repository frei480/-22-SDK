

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [Массив сопряжений (Интерфейсы ksMateConstraintCollection, IMateConstraintCollection) ](ksmateconstraintcollection.md) > [IMateConstraintCollection - методы ](ksmateconstraintcollection_methods.md) GetSafeArrayByObj - Сформировать массив SAFEARRAY параметров сопряжений по объекту | Scroll [ [ [ ](ksmateconstraintcollection_findit.md "К следующему разделу")](ksmateconstraintcollection_methods.md "На уровень выше")](ksmateconstraintcollection_getcount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmateconstraintcollection.md)

Синтаксис Automation:

BOOL GetSafeArrayByObj( LPDISPATCH obj, VARIANT * pArray );

Синтаксис COM:

BOOL GetSafeArrayByObj( LPUNKNOWN obj, VARIANT * pArray );

Входные параметры:

| obj | \- указатель на объект. |
| --- | --- |
  
Выходные параметры:

| pArray | \- указатель на массив параметров сопряжений. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Тип выходного массива VT_ARRAY | VT_UNKNOWN. Элемент, лежащий в массиве, IMateConstraint.

2\. Входной объект либо компонент IPart, тогда будет сформирован массив всех сопряжений для этого компонента, либо объект модели, который может фигурировать в сопряжениях.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |