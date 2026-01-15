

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [Массив объектов Дерева построения (Интерфейсы ksFeatureCollection, IFeatureCollection) ](ksfeaturecollection.md) > [ksFeatureCollection - методы ](ksfeaturecollection_methods.md) AttributeCollection - Получить массив атрибутов | Scroll [ [ [ ](ksfeaturecollection_clear.md "К следующему разделу")](ksfeaturecollection_methods.md "На уровень выше")](ksfeaturecollection_addbefore.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfeaturecollection.md)

Синтаксис Automation:

ksAttribute3DCollection* AttributeCollection (long key1,

long key2,

long key3,

long key4,

double numb);

Синтаксис COM:

LPATTRIBUTE3DCOLLECTION AttributeCollection (long key1,

long key2,

long key3,

long key4,

double numb);

Входные параметры:

| key1, key2, key3, key4 | \- ключи для поиска по ключам либо 0, |
| --- | --- |
| numb | \- номер типа атрибута для поиска по номеру либо 0. |
  
Возвращаемое значение:

| Указатель на массив атрибутов [ksAttribute3DCollection](ksattribute3dcollection.md) |  |
| --- | --- |
  
Примечание:

Атрибут - это дополнительная неграфическая информация, связанная с объектом или несколькими объектами чертежа. Такая информация может быть представлена в виде числа, строки текста, а также таблицы с фиксированным или переменным числом строк.

Значения атрибутов могут использоваться для поиска объектов, а также обрабатываться различными приложениями, например, системой проектирования спецификаций, различными расчетными программами и т.п.

Типы (описания структуры) атрибутов могут храниться как непосредственно в документе, так и в специальных файлах - библиотеках типов атрибутов. Эти файлы имеют расширение lat.

[Структура параметров табличного атрибута](structattribute.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |