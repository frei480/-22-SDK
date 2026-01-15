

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) EntityCollection - Получить указатель на интерфейс динамического массива объектов заданного типа, выбранных в документе | Scroll [ [ [ ](ksdocument3d_excludefeaturesafter.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_deleteobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

LPDISPATCH EntityCollection (short objType, BOOL checkEntity);

Синтаксис COM:

LPENTITYCOLLECTION EntityCollection (short objType,BOOL checkEntity);

Входные параметры:

| objType | \- [тип объектов](obj3dtype.md), содержащихся в массиве, |
| --- | --- |
| checkEntity | \- признак проверки для вновь добавляемых объектов на NULL (TRUE - проверка включена, FALSE - проверка выключена и в массив можно добавить NULL). |
  
Возвращаемое значение:

|  | \- указатель на интерфейс динамического массива объектов ksEntityCollection или [IEntityCollection](ksentitycollection.md). |
| --- | --- |
  
Примечание:

Массив создается пустым. Метод[ Refresh](ksentitycollection_refresh.md) для полученного массива не работает.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |