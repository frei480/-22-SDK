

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [Интерфейс массива атрибутов объектов модели (Интерфейсы ksAttribute3DCollection, IAttribute3DCollection) ](ksattribute3dcollection.md) > [IAttribute3DCollection - методы ](ksattribute3dcollection_methods.md) Select - Выделить атрибуты данного типа или с данными ключами | Scroll [ [ [ ](ksattribute3d.md "К следующему разделу")](ksattribute3dcollection_methods.md "На уровень выше")](ksattribute3dcollection_refresh.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattribute3dcollection.md)

Синтаксис

BOOL Select (long key1,

long key2,

long key3,

long key4,

double numb,

int objType);

Входные параметры:

| key1, key2, key3, key4 | \- ключи для поиска по ключам либо 0, |
| --- | --- |
| numb | \- номер типа атрибута для поиска по номеру либо 0, |
| objType | \- тип объекта: все объекты дерева построений, кроме компонентов, сопряжений, группы сопряжений. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |