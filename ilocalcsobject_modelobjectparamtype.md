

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс ILocalCSObject ](ilocalcsobject.md) > [ILocalCSObject - свойства ](ilocalcsobject_props.md) ModelObjectParamType - Тип параметров объекта | Scroll [ [ [ ](ilocalcsobject_localcoordinatesystem.md "К следующему разделу")](ilocalcsobject_props.md "На уровень выше")](ilocalcsobject_coordinatesystem.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcsobject.md)

Тип данных: из перечисления [ksModelObjectParamTypeEnum](ksmodelobjectparamtypeenum.md)

Синтаксис Automation:

| ModelObjectParamType = Object.ModelObjectParamType | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ModelObjectParamType = ModelObjectParamType | Установить свойство ([* ](1.md)) |
| ModelObjectParamType = Object.GetModelObjectParamType() | Получить свойство ([**](2.md)) |
| Object.SetModelObjectParamType( ModelObjectParamType ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ModelObjectParamType( &ModelObjectParamType ) | Получить свойство |
| --- | --- |
| Object.put_ModelObjectParamType( ModelObjectParamType ) | Установить свойство |
  
Примечание:

Свойство позволяет установить тип параметров объекта.

После установки данного свойства параметры объекта будут выдаваться пересчитанными в установленную систему координат. При установке параметров также будет производиться пересчет параметров. Для правильной работы библиотек требуется установить нужный тип параметров, получить или изменить параметры и вернуть тип параметров ksMOPartAllParam-Параметры в системе координат детали (см. [ksModelObjectParamTypeEnum](ksmodelobjectparamtypeenum.md)-Тип параметров объекта).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |