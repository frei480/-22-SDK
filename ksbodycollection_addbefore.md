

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейс массива трехмерных тел (Интерфейсы ksBodyCollection, IBodyCollection) ](ksbodycollection.md) > [IBodyCollection - методы ](ksbodycollection_methods.md) AddBefore - Добавить объект перед указанным объектом в массиве | Scroll [ [ [ ](ksbodycollection_clear.md "К следующему разделу")](ksbodycollection_methods.md "На уровень выше")](ksbodycollection_addat.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksbodycollection.md)

Синтаксис Automation:

BOOL AddBefore(LPDISPATCH body, LPDISPATCH base);

Синтаксис COM:

BOOL AddBefore(LPBODY body, LPBODY base);

Входные параметры:

| body | \- указатель на интерфейс [ksBody](ksbody.md) или [IBody](ksbody.md) добавляемого объекта, |
| --- | --- |
| base | \- указатель на интерфейс [ksBody](ksbody.md) или [IBody](ksbody.md) базового объекта. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Указатели на интерфейсы добавляемого и базового объекта body и base не должны быть равны 0.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |