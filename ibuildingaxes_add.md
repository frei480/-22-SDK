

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IBuildingAxes ](ibuildingaxes.md) > [IBuildingAxes - методы ](ibuildingaxes_methods.md) Add - Создать ось | Scroll [ [ [ ](imarks.md "К следующему разделу")](ibuildingaxes_methods.md "На уровень выше")](ibuildingaxes_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibuildingaxes.md)

Синтаксис Automation:

LPDISPATH Add( DrawingObjectTypeEnum type );

Синтаксис COM:

HRESULT Add( DrawingObjectTypeEnum type, IBuildingAxis** Result);

Входные параметры:

|  | type - тип объекта из перечисления [DrawingObjectTypeEnum](objtypes.md). |
| --- | --- |
  
Возможные значения type:

| ksDrStraightAxis | 56 | [IStraightAxis](istraightaxis.md) Прямая ось, |
| --- | --- | --- |
| ksDrCircleAxis | 58 | [ICircleAxis](icircleaxis.md) Круговая ось, |
| ksDrArcAxis | 59 | [IArcAxis](iarcaxis.md) Дуговая ось. |
  
Возвращаемое значение:

| Result | \- Указатель на базовый интерфейс для строительных осей [IBuildingAxis](ibuildingaxis.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать новый интерфейс строительной оси. После получения нового интерфейса нужно задать параметры марки и вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |