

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [IFeature - свойства ](ksfeature_props.md) type - Тип объекта модели | Scroll [ [ [ ](ksfeature_updatestamp.md "К следующему разделу")](ksfeature_props.md "На уровень выше")](ksfeature_objecterror.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfeature.md)

Тип данных: short

Синтаксис Automation:

| type = iFeature.type | Получить свойство ([* ](1.md)) |
| --- | --- |
| type = iFeature.GetType() | Получить свойство ([**](2.md)) |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Тип возвращаемого объекта может принимать значения:

| o3d_part | \- деталь, |  |
| --- | --- | --- |
| o3d_entity | \- объект, |  |
| o3d_mateConstraint | \- сопряжение, |  |
| o3d_body | -тело. | [IBody](ksbody.md)[ ](ksbody.md)[или ](ksbody.md)[ksBody](ksbody.md)[.](ksbody.md) |
  
Выбирается из [Obj3dType](obj3dtype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |