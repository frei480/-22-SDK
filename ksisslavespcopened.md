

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksIsSlaveSpcOpened - Проверить, открыто ли окно спецификации в подчиненном режиме | Scroll [ [ [ ](ksmodulespecification.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksismodulespecificationactive.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksIsSlaveSpcOpened](ksdocument2d_ksisslavespcopened.md).

Синтаксис:

int ksIsSlaveSpcOpened (reference doc);

Входные параметры:

| doc | \- указатель на документ. |
| --- | --- |
  
Возвращаемое значение:

| 0 | \- окно спецификации в Slave режиме не открыто, |
| --- | --- |
| 1 | \- окно спецификации в Slave режиме открыто, |
| 2 | \- окно спецификации в Slave режиме открыто и активно. |
  
Примечание.

Если doc = 0, метод вызывается для активного документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |