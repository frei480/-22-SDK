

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksViewGetDensity - Выбрать из диалога плотность | Scroll [ [ [ ](kompasobject_ksviewgetdensityandmaterial.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_kssetsysoptions.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksViewGetDensity](ksviewgetdensity.md).

Синтаксис Automation:

double ksViewGetDensity (long HWindow);

Входной параметр:

| HWindow | \- дескриптор "родительского" окна или NULL. |
| --- | --- |
  
Возвращаемое значение:

| плотность (г/куб.мм) | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Плотность выбирается из системного [файла плотностей graphic.dns](sys_density_file.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |