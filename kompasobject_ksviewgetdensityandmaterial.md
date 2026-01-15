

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksViewGetDensityAndMaterial - Выбрать из диалога плотность и наименование материала | Scroll [ [ [ ](kompasobject_loaddsk.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksviewgetdensity.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksViewGetDensityAndMaterial](ksviewgetdensityandmaterial.md).

Синтаксис Automation:

BSTR ksViewGetDensityAndMaterial (double *density, long HWindow);

Входные параметры:

| Hwindow | \- дескриптор окна. |
| --- | --- |
  
Выходные параметры:

| density | \- плотность (г/куб.мм) |
| --- | --- |
  
Возвращаемое значение:

| Строка с обозначением материала | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание:

Плотность выбирается из системного[ файла плотностей graphic.dns](sys_density_file.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |