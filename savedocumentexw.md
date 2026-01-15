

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Общие функции ](common_docum_fncts.md) SaveDocumentExW - Сохранить документ в выбранной версии (Unicode) | Scroll [ [ [ ](getdocoptions.md "К следующему разделу")](common_docum_fncts.md "На уровень выше")](savedocumentex.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSaveDocumentEx](ksdocument2d_kssavedocumentex.md).

Синтаксис:

int LIB_FUNC SaveDocumentExW (reference doc, LPWSTR fileName, int version);

Входные параметры:

| doc | \- указатель на документ, |
| --- | --- |
| fileName | \- полное имя файла, |
| version | \- версия для сохранения: -1 - в предыдущую версию, 0 - в текущую версию, 1 - в версию 5.11. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Если doc = 0, метод сохраняет текущий документ.

2\. Если fileName = NULL, то используется имя файла из документа. Если же и в документе отсутствует имя файла, то взводится ошибка.

3\. При использовании ANSI следует использовать функцию [SaveDocumentEx](savedocumentex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |