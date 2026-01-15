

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


| » Нет разделов более высокого уровня « ksGetTextAlign, ksSetTextAlign - Пример использования | Scroll |
| --- | --- |
  
reference iter = ::CreateIterator(TEXT_OBJ, 0); // итератор по всем текстам документа

if (iter) {

reference txt = ::MoveIterator(iter, 'F'); // первый текст

while (::ExistObj(txt)) { // пройдем по всем текстам

if (::ksGetTextAlign(txt) == txta_Left) // если точка привязки текста слева

::ksSetTextAlign(txt, txta_Right); // установим ее справа

txt = ::MoveIterator(iter, 'N'); // следующий текст

}

}

::DeleteIterator(iter); // удалим итератор

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |