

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [IPoint3D - свойства ](ipoint3d_props.md) AssociationObject - Опорный объект | Scroll [ [ [ ](ipoint3d_parameters.md "К следующему разделу")](ipoint3d_props.md "На уровень выше")](ipoint3d_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipoint3d.md)

Тип данных: указатель на интерфейс объекта [IModelObject](imodelobject.md)

Синтаксис Automation:

| AssociationObject = iObject.AssociationObject; | Получить свойство ([* ](1.md)) |
| --- | --- |
| AssociationObject = iObject.GetAssociationObject(); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_AssociationObject( &AssociationObject ); | Получить свойство |
| --- | --- |
  
Примечание.

1\. Установить значение свойства можно только при типе параметров "по координатам" [IPoint3D::ParameterType](ipoint3d_parametertype.md).

2\. Для установки объекта необходимо вызвать функцию [IPoint3D::SetAssociationObject](ipoint3d_setassociationobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |