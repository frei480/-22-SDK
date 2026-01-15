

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Массив компонентов сборки (Интерфейсы ksPartCollection и IPartCollection) ](kspartcollection.md) > [ksPartCollection - методы ](kspartcollection_methods.md) SetByIndex - Заменить компонент в массиве по индексу | Scroll [ [ [ ](kspart.md "К следующему разделу")](kspartcollection_methods.md "На уровень выше")](kspartcollection_refresh.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspartcollection.md)

Синтаксис Automation:

BOOL SetByIndex (LPDISPATCH part,

long index);

Синтаксис COM:

BOOL SetByIndex (LPPART part,

unsigned long index);

Входные параметры:

| part | \- указатель на интерфейс компонента [ksPart](kspart.md) или [IPart](kspart.md), |
| --- | --- |
| index | \- индекс заменяемого компонента в массиве. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |