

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


| » Нет разделов более высокого уровня « ksGetLibraryAttrTypesArray - Пример использования | Scroll |
| --- | --- |
  
//получим массив типов атрибутов в spc.lat

reference typeArr = ksGetLibraryAttrTypesArray(("d:\\\0\\\Spc.lat")); // полное имя библиотеки стилей

if (typeArr) {

char buf[128];

//определим количество типов и отобразим на экране

int count = GetArrayCount(typeArr);

sprintf(buf, "count = %d", count);

Message(buf);

//в цикле получим информацию о каждом типе и отобразим на экране

for (uint i = 0; i < count; i) {

LibraryAttrTypeParam par;

GetArrayItem(typeArr, // указатель на массив

i, // индекс в массиве (нумерация начинается с 0)

&par, // указатель на структуру элемента

sizeof(LibraryAttrTypeParam)); // размер структуры элемента

sprintf(buf, "ID = %f\nname=%s", par.typeId, par.name);

Message(buf);

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |