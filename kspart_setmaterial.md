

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) SetMaterial - Установить материал детали | Scroll [ [ [ ](kspart_setobject.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_setmateconstraintobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

BOOL SetMaterial (BSTR name,

double density);

Синтаксис COM:

BOOL SetMaterial (LPOLESTR name,

double density);

Входные параметры:

| name | \- название материала, |
| --- | --- |
| density | \- плотность материала (г/куб.см). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечания:

1\. Компонент, у которого меняется материал, должен быть деталью.

2\. Компонент не должен быть деталью из библиотеки моделей или стандартным элементом.

3\. Метод используется в детали для верхнего компонента, в сборках - для вставленных деталей.

4\. Изменение материала вступает в силу после вызова метода [ksPart::Update](kspart_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |