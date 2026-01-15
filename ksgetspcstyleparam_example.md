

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


| » Нет разделов более высокого уровня « ksGetSpcStyleParam - пример использования | Scroll |
| --- | --- |
  
SpcStyleParam par; // параметры стиляСП

::memset(&par.layoutName1, 0, sizeof(SpcStyleParam)); // очищаем структуру

// Получить параметры для стиля спецификации с номером numb из библиотеки nameLib

::ksGetSpcStyleParam ("graphic.lyt", // имя библиотеки стилей

1, // номер стиля спецификации

&par, // структура параметров

sizeof (SpcStyleParam), // размер структуры параметров

ALLPARAM); // вернуть все параметры стиля спецификации

::Message (par.layoutName1); // имя файла библиотеки оформлений для первого листа

::Message(par.tuning.predefinedTextFileName); // имя файла предопределенных текстов

int count = ::GetArrayCount (par.arrColumn); // количество элементов в массиве

for (int i = 0; i < count; i) { // проходим по массиву стилей колонок СП

SpcStyleColumnParam param; // структура параметров стиля

//колонки спецификации

::GetArrayItem(par.arrColumn, i, &param, sizeof(SpcStyleColumnParam));

// считываем i-й элемент массива

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |