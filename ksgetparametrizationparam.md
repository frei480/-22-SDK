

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksGetParametrizationParam - Получить интерфейс параметров параметризации объектов | Scroll [ [ [ ](ksgetsnapinfo.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](ksgetorthomode.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::GetParamStruct](kompasobject_getparamstruct.md). В метод необходимо передать константу ko_ParametrizationParam.

Синтаксис:

IParametrizationParam * ksGetParametrizationParam();

Возвращаемое значение:

| Указатель на интерфейс параметров параметризации объектов [IParametrizationParam](ksparametrizationparam.md) | \- в случае успешного завершения, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание:

Данная функция используется совместно с ksParametrizeObjects. Объявление интерфейса IParametrizationParam дано в библиотеке типов kAPI2D5COM.tlb.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |