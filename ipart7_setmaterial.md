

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - методы ](ipart7_methods.md) SetMaterial - Установить материал и плотность компонента | Scroll [ [ [ ](ipart7_transformpoint.md "К следующему разделу")](ipart7_methods.md "На уровень выше")](ipart7_setdummyembodiment.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Синтаксис Automation:

BOOL SetMaterial( LPCTSTR Name, double density);

Синтаксис COM:

HRESULT SetMaterial( [in] BSTR Name, [in] double Density, [out, retval] VARIANT_BOOL* PVal);

Входные параметры:

| Name | \- наименование материала, |
| --- | --- |
| Density | \- плотность материала (г/куб.мм). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечания:

1\. Компонент, у которого меняется материал, должен быть деталью.

2\. Компонент не должен быть деталью из библиотеки моделей или стандартным элементом.

3\. Метод используется в детали для верхнего компонента, в сборках - для вставленных деталей, открытых на редактирование.

4\. Изменение материала и плотности вступает в силу после вызова метода [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |