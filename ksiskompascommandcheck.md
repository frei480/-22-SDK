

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksIsKompasCommandCheck - Проверить нажата ли кнопка команды | Scroll [ [ [ ](ksiskompascommandenable.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](ksisexportavailable.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при использовании Automation – [KompasObject::ksIsKompasCommandCheck](kompasobject_ksiskompascommandcheck.md).

Синтаксис:

int LIB_FUNC ksIsKompasCommandCheck (long commandID);

Входные параметры:

| commandID | \- константа из перечисления [ProcessTypeEnum](processtypeenum.md) или [ksKompasCommandEnum](kskompascommandenum.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- кнопка нажата, |
| --- | --- |
| 0 | \- кнопка отжата. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |