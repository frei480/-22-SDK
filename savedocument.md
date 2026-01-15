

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Общие функции ](common_docum_fncts.md) SaveDocument - Сохранить документ (чертеж, фрагмент, спецификацию, текстовый документ, деталь, сборку) | Scroll [ [ [ ](savedocumentex.md "К следующему разделу")](common_docum_fncts.md "На уровень выше")](closedocument.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](create_open_close_save_document.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSaveDocument](ksdocument2d_kssavedocument.md).

Синтаксис:

int SaveDocument (reference sheet,

char * fileName);

Входные параметры:

| sheet | \- указатель на сохраняемый документ. |
| --- | --- |
  
Выходные параметры:

| fileName | \- полное имя файла, в котором требуется сохранить документ. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Если sheet = 0, сохраняется текущий документ.

2\. Если fileName - NULL, используется имя файла из документа (т.е. параметр fileName определяет имя файла при сохранении в режиме Save As...). Если и в документе имя файла также NULL, появляется ошибка.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |