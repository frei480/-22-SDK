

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksKompasVariant – вернуть версию приложения Компас: Компас - Строитель, Компас - Студент, Иностранная версия и т.д. | Scroll [ [ [ ](ksmodule3d.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](ksisstudyversion.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

int LIB_FUNC ksKompasVariant();

Возвращаемое значение:

|  | Возвращается значение, состоящее из битовых флагов, заданных в перечислении [ksKompasVariantEnum](kskompasvariantenum.md). В возвращаемом значении может быть взведено несколько флагов одновременно. Например, ksKompasSpds (Компас-строитель) и ksKompasGraphic (КОМПАС-График - Без 3D). Дополнительно может быть взведен флаг ksKompasLatin, если запущена локализованная иностранная версия. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |