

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetWidthColumnSpc - Получить ширину колонки или текста в колонке | Scroll [ [ [ ](ksismodulespecificationactive.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgettuningspcstyleparamw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данного метода при использовании Automation - метод [ksSpecification::ksGetWidthColumnSpc](ksspecification_ksgetwidthcolumnspc.md).

Синтаксис Automation:

double ksGetWidthColumnSpc (int numColumn,

unsigned char cellOrText)

Входные параметры:

| numColumn | \- номер колонки, |
| --- | --- |
| cellOrText | \- признак объекта, ширину которого требуется узнать: 1 - колонка, 0 - текст в колонке. |
  
Возвращаемое значение:

|  | ширина колонки или текста в колонке. |
| --- | --- |
  
Примечание:

Номер колонки должен начинаться с единицы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |