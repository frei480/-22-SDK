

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы копирования ](int_copy.md) > [Интерфейс массива удаленных индексов для операций копирования и массивов компонентов (ksDeletedCopyCollection и IDeletedCopyCollection) ](ksdeletedcopycollection.md) > [ksDeletedCopyCollection - методы ](ksdeletedcopycollection_methods.md) FindIt - Получить индекс элемента в массиве | Scroll [ [ [ ](ksdeletedcopycollection_first.md "К следующему разделу")](ksdeletedcopycollection_methods.md "На уровень выше")](ksdeletedcopycollection_detachbyindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdeletedcopycollection.md)

Синтаксис Automation:

long FindIt (long index1, long index2);

Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| -1 | \- если элемент не найден. |
  
Синтаксис COM:

unsigned long FindIt ( long index1, long index2);

Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| 0xffffffff | \- если элемент не найден. |
  
Входные параметры:

| index1, index2 | \- индексы удаленной копии в узоре. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |