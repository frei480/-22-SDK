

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) > [Массив граней (Интерфейсы ksFaceCollection, IFaceCollection) ](ksfacecollection.md) > [IFaceCollection - методы ](ksfacecollection_methods.md) FindIt - Получить индекс элемента в массиве | Scroll [ [ [ ](ksfacecollection_getbyindex.md "К следующему разделу")](ksfacecollection_methods.md "На уровень выше")](ksfacecollection_first.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfacecollection.md)

Синтаксис Automation:

long FindIt (LPDISPATCH entity);

Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| -1 | \- если элемент не найден. |
  
Синтаксис COM:

unsigned long FindIt(LPFACEDEFINITION entity);

Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| SYS_MAX_UINT | \- если элемент не найден. |
  
Входные параметры:

| entity | \- указатель на интерфейс компонента [ksFaceDefinition](ksfacedefinition.md) или [IFaceDefinition](ksfacedefinition.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |