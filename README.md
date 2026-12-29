Last updated: 2026-12-02

# مكتبة pefile للغة APL

قراءة ملفات PE. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pefile`.

## التثبيت

```
عمار مكتبة تحميل pefile
```

أو من داخل مشروعك:

```apl
استورد pefile
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pefile`، فلازم تكون متسطبة:

```
pip install pefile
```

## الكلمات اللي بتضيفها

**237 عنصراً عربياً** (الدوال: 200، الثوابت: 37).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بي_إي_فايل_PE` | `pefile.PE` | دالة |
| `بي_إي_فايل_PE_أغلق` | `pefile.PE.close` | دالة |
| `بي_إي_فايل_PE_ادجوست_بوينتير_إلى_راو_بيانات` | `pefile.PE.adjust_PointerToRawData` | دالة |
| `بي_إي_فايل_PE_ادجوست_سيكتيون_اليجنمينت` | `pefile.PE.adjust_SectionAlignment` | دالة |
| `بي_إي_فايل_PE_اكتب` | `pefile.PE.write` | دالة |
| `بي_إي_فايل_PE_بارس_بيانات_ديريكتوريس` | `pefile.PE.parse_data_directories` | دالة |
| `بي_إي_فايل_PE_بارس_تأخير_يمبورت_ديريكتوري` | `pefile.PE.parse_delay_import_directory` | دالة |
| `بي_إي_فايل_PE_بارس_ديبوج_ديريكتوري` | `pefile.PE.parse_debug_directory` | دالة |
| `بي_إي_فايل_PE_بارس_ديريكتوري_باوند_يمبورتس` | `pefile.PE.parse_directory_bound_imports` | دالة |
| `بي_إي_فايل_PE_بارس_ديريكتوري_تلس` | `pefile.PE.parse_directory_tls` | دالة |
| `بي_إي_فايل_PE_بارس_ديريكتوري_حمّل_إعداد` | `pefile.PE.parse_directory_load_config` | دالة |
| `بي_إي_فايل_PE_بارس_ديناميك_ريلوكاتيونس` | `pefile.PE.parse_dynamic_relocations` | دالة |
| `بي_إي_فايل_PE_بارس_ريتش_هيدير` | `pefile.PE.parse_rich_header` | دالة |
| `بي_إي_فايل_PE_بارس_ريساورسيس_ديريكتوري` | `pefile.PE.parse_resources_directory` | دالة |
| `بي_إي_فايل_PE_بارس_ريساورك_بيانات_ينتري` | `pefile.PE.parse_resource_data_entry` | دالة |
| `بي_إي_فايل_PE_بارس_ريساورك_ينتري` | `pefile.PE.parse_resource_entry` | دالة |
| `بي_إي_فايل_PE_بارس_ريلوكاتيونس` | `pefile.PE.parse_relocations` | دالة |
| `بي_إي_فايل_PE_بارس_ريلوكاتيونس_ديريكتوري` | `pefile.PE.parse_relocations_directory` | دالة |
| `بي_إي_فايل_PE_بارس_ريلوكاتيونس_ويث_فورمات` | `pefile.PE.parse_relocations_with_format` | دالة |
| `بي_إي_فايل_PE_بارس_سيكتيونس` | `pefile.PE.parse_sections` | دالة |
| `بي_إي_فايل_PE_بارس_فونكتيون_وفيريد_بيانات` | `pefile.PE.parse_function_override_data` | دالة |
| `بي_إي_فايل_PE_بارس_فيرسيون_ينفورماتيون` | `pefile.PE.parse_version_information` | دالة |
| `بي_إي_فايل_PE_بارس_يكسبورت_ديريكتوري` | `pefile.PE.parse_export_directory` | دالة |
| `بي_إي_فايل_PE_بارس_يكسيبتيونس_ديريكتوري` | `pefile.PE.parse_exceptions_directory` | دالة |
| `بي_إي_فايل_PE_بارس_يماج_أساس_ريلوكاتيون_قائمة` | `pefile.PE.parse_image_base_relocation_list` | دالة |
| `بي_إي_فايل_PE_بارس_يمبورت_ديريكتوري` | `pefile.PE.parse_import_directory` | دالة |
| `بي_إي_فايل_PE_بارس_يمبورتس` | `pefile.PE.parse_imports` | دالة |
| `بي_إي_فايل_PE_برينت_معلومات` | `pefile.PE.print_info` | دالة |
| `بي_إي_فايل_PE_تريم` | `pefile.PE.trim` | دالة |
| `بي_إي_فايل_PE_جلب_بايتات_فروم_بيانات` | `pefile.PE.get_bytes_from_data` | دالة |
| `بي_إي_فايل_PE_جلب_بيانات` | `pefile.PE.get_data` | دالة |
| `بي_إي_فايل_PE_جلب_بيانات_فروم_دورد` | `pefile.PE.get_data_from_dword` | دالة |
| `بي_إي_فايل_PE_جلب_بيانات_فروم_قورد` | `pefile.PE.get_data_from_qword` | دالة |
| `بي_إي_فايل_PE_جلب_بيانات_فروم_كلمة` | `pefile.PE.get_data_from_word` | دالة |
| `بي_إي_فايل_PE_جلب_دورد_عند_رفا` | `pefile.PE.get_dword_at_rva` | دالة |
| `بي_إي_فايل_PE_جلب_دورد_فروم_بيانات` | `pefile.PE.get_dword_from_data` | دالة |
| `بي_إي_فايل_PE_جلب_دورد_فروم_وفسيت` | `pefile.PE.get_dword_from_offset` | دالة |
| `بي_إي_فايل_PE_جلب_رفا_فروم_وفسيت` | `pefile.PE.get_rva_from_offset` | دالة |
| `بي_إي_فايل_PE_جلب_ريتش_هيدير_هاش` | `pefile.PE.get_rich_header_hash` | دالة |
| `بي_إي_فايل_PE_جلب_ريساورسيس_سترينجس` | `pefile.PE.get_resources_strings` | دالة |
| `بي_إي_فايل_PE_جلب_سيكتيون_حسب_رفا` | `pefile.PE.get_section_by_rva` | دالة |
| `بي_إي_فايل_PE_جلب_سيكتيون_حسب_وفسيت` | `pefile.PE.get_section_by_offset` | دالة |
| `بي_إي_فايل_PE_جلب_فيسيكال_حسب_رفا` | `pefile.PE.get_physical_by_rva` | دالة |
| `بي_إي_فايل_PE_جلب_قورد_عند_رفا` | `pefile.PE.get_qword_at_rva` | دالة |
| `بي_إي_فايل_PE_جلب_قورد_فروم_بيانات` | `pefile.PE.get_qword_from_data` | دالة |
| `بي_إي_فايل_PE_جلب_قورد_فروم_وفسيت` | `pefile.PE.get_qword_from_offset` | دالة |
| `بي_إي_فايل_PE_جلب_كلمة_عند_رفا` | `pefile.PE.get_word_at_rva` | دالة |
| `بي_إي_فايل_PE_جلب_كلمة_فروم_بيانات` | `pefile.PE.get_word_from_data` | دالة |
| `بي_إي_فايل_PE_جلب_كلمة_فروم_وفسيت` | `pefile.PE.get_word_from_offset` | دالة |
| `بي_إي_فايل_PE_جلب_ميموري_مابيد_يماج` | `pefile.PE.get_memory_mapped_image` | دالة |
| `بي_إي_فايل_PE_جلب_نص_عند_رفا` | `pefile.PE.get_string_at_rva` | دالة |
| `بي_إي_فايل_PE_جلب_نص_فروم_بيانات` | `pefile.PE.get_string_from_data` | دالة |
| `بي_إي_فايل_PE_جلب_نص_و_عند_رفا` | `pefile.PE.get_string_u_at_rva` | دالة |
| `بي_إي_فايل_PE_جلب_وارنينجس` | `pefile.PE.get_warnings` | دالة |
| `بي_إي_فايل_PE_جلب_وفسيت_فروم_رفا` | `pefile.PE.get_offset_from_rva` | دالة |
| `بي_إي_فايل_PE_جلب_وفيرلي` | `pefile.PE.get_overlay` | دالة |
| `بي_إي_فايل_PE_جلب_وفيرلي_بيانات_بدء_وفسيت` | `pefile.PE.get_overlay_data_start_offset` | دالة |
| `بي_إي_فايل_PE_جلب_يكسفاش` | `pefile.PE.get_exphash` | دالة |
| `بي_إي_فايل_PE_جلب_يمبورت_تابل` | `pefile.PE.get_import_table` | دالة |
| `بي_إي_فايل_PE_جلب_يمفاش` | `pefile.PE.get_imphash` | دالة |
| `بي_إي_فايل_PE_جينيرات_تشيكسوم` | `pefile.PE.generate_checksum` | دالة |
| `بي_إي_فايل_PE_دورد_اليجن` | `pefile.PE.dword_align` | دالة |
| `بي_إي_فايل_PE_ريلوكات_يماج` | `pefile.PE.relocate_image` | دالة |
| `بي_إي_فايل_PE_شو_وارنينجس` | `pefile.PE.show_warnings` | دالة |
| `بي_إي_فايل_PE_ضبط_بايتات_عند_رفا` | `pefile.PE.set_bytes_at_rva` | دالة |
| `بي_إي_فايل_PE_ضبط_بايتات_عند_وفسيت` | `pefile.PE.set_bytes_at_offset` | دالة |
| `بي_إي_فايل_PE_ضبط_بيانات_بايتات` | `pefile.PE.set_data_bytes` | دالة |
| `بي_إي_فايل_PE_ضبط_دورد_عند_رفا` | `pefile.PE.set_dword_at_rva` | دالة |
| `بي_إي_فايل_PE_ضبط_دورد_عند_وفسيت` | `pefile.PE.set_dword_at_offset` | دالة |
| `بي_إي_فايل_PE_ضبط_قورد_عند_رفا` | `pefile.PE.set_qword_at_rva` | دالة |
| `بي_إي_فايل_PE_ضبط_قورد_عند_وفسيت` | `pefile.PE.set_qword_at_offset` | دالة |
| `بي_إي_فايل_PE_ضبط_كلمة_عند_رفا` | `pefile.PE.set_word_at_rva` | دالة |
| `بي_إي_فايل_PE_ضبط_كلمة_عند_وفسيت` | `pefile.PE.set_word_at_offset` | دالة |
| `بي_إي_فايل_PE_فرّغ_قاموس` | `pefile.PE.dump_dict` | دالة |
| `بي_إي_فايل_PE_فرّغ_معلومات` | `pefile.PE.dump_info` | دالة |
| `بي_إي_فايل_PE_فورمات_خطأ` | `pefile.PEFormatError` | دالة |
| `بي_إي_فايل_PE_فول_حمّل` | `pefile.PE.full_load` | دالة |
| `بي_إي_فايل_PE_فيريفي_تشيكسوم` | `pefile.PE.verify_checksum` | دالة |
| `بي_إي_فايل_PE_ميرج_موديفيد_سيكتيون_بيانات` | `pefile.PE.merge_modified_section_data` | دالة |
| `بي_إي_فايل_PE_نورماليز_يمبورت_فا` | `pefile.PE.normalize_import_va` | دالة |
| `بي_إي_فايل_PE_يس_دريفير` | `pefile.PE.is_driver` | دالة |
| `بي_إي_فايل_PE_يس_دل` | `pefile.PE.is_dll` | دالة |
| `بي_إي_فايل_PE_يس_يكس` | `pefile.PE.is_exe` | دالة |
| `بي_إي_فايل_PE_يملك_ديناميك_ريلوكس` | `pefile.PE.has_dynamic_relocs` | دالة |
| `بي_إي_فايل_PE_يملك_ريلوكس` | `pefile.PE.has_relocs` | دالة |
| `بي_إي_فايل_أساس_ريلوكاتيون_بيانات` | `pefile.BaseRelocationData` | دالة |
| `بي_إي_فايل_ادريس_ضبط` | `pefile.AddressSet` | دالة |
| `بي_إي_فايل_ادريس_ضبط_أضف` | `pefile.AddressSet.add` | دالة |
| `بي_إي_فايل_ادريس_ضبط_ديف` | `pefile.AddressSet.diff` | دالة |
| `بي_إي_فايل_الأقل_حديثاً_ذاكرة_مؤقتة` | `pefile.lru_cache` | دالة |
| `بي_إي_فايل_بارس_سترينجس` | `pefile.parse_strings` | دالة |
| `بي_إي_فايل_باوند_يمبورت_ديسك_بيانات` | `pefile.BoundImportDescData` | دالة |
| `بي_إي_فايل_باوند_يمبورت_ريف_بيانات` | `pefile.BoundImportRefData` | دالة |
| `بي_إي_فايل_بد_ديناميك_ريلوكاتيون_بيانات` | `pefile.BddDynamicRelocationData` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب` | `pefile.PrologEpilogOp` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_الوك_سمال` | `pefile.PrologEpilogOpAllocSmall` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_الوك_سمال_جلب_الوك_حجم` | `pefile.PrologEpilogOpAllocSmall.get_alloc_size` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_الوك_لارج` | `pefile.PrologEpilogOpAllocLarge` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_الوك_لارج_جلب_الوك_حجم` | `pefile.PrologEpilogOpAllocLarge.get_alloc_size` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_الوك_لارج_طول_ين_كود_ستروكتوريس` | `pefile.PrologEpilogOpAllocLarge.length_in_code_structures` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_بوش_ريج` | `pefile.PrologEpilogOpPushReg` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_بوش_فرام` | `pefile.PrologEpilogOpPushFrame` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_XMM` | `pefile.PrologEpilogOpSaveXMM` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_XMM_جلب_وفسيت` | `pefile.PrologEpilogOpSaveXMM.get_offset` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_XMM_طول_ين_كود_ستروكتوريس` | `pefile.PrologEpilogOpSaveXMM.length_in_code_structures` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_XMM_فار` | `pefile.PrologEpilogOpSaveXMMFar` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_XMM_فار_جلب_وفسيت` | `pefile.PrologEpilogOpSaveXMMFar.get_offset` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_XMM_فار_طول_ين_كود_ستروكتوريس` | `pefile.PrologEpilogOpSaveXMMFar.length_in_code_structures` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_ريج` | `pefile.PrologEpilogOpSaveReg` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_ريج_جلب_وفسيت` | `pefile.PrologEpilogOpSaveReg.get_offset` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_ريج_طول_ين_كود_ستروكتوريس` | `pefile.PrologEpilogOpSaveReg.length_in_code_structures` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_ريج_فار` | `pefile.PrologEpilogOpSaveRegFar` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_ريج_فار_جلب_وفسيت` | `pefile.PrologEpilogOpSaveRegFar.get_offset` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ساف_ريج_فار_طول_ين_كود_ستروكتوريس` | `pefile.PrologEpilogOpSaveRegFar.length_in_code_structures` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ضبط_FP` | `pefile.PrologEpilogOpSetFP` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ضبط_FP_ينيتياليز` | `pefile.PrologEpilogOpSetFP.initialize` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_طول_ين_كود_ستروكتوريس` | `pefile.PrologEpilogOp.length_in_code_structures` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_يبيلوج_ماركير` | `pefile.PrologEpilogOpEpilogMarker` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_يبيلوج_ماركير_جلب_وفسيت` | `pefile.PrologEpilogOpEpilogMarker.get_offset` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_يبيلوج_ماركير_طول_ين_كود_ستروكتوريس` | `pefile.PrologEpilogOpEpilogMarker.length_in_code_structures` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_يبيلوج_ماركير_يس_فاليد` | `pefile.PrologEpilogOpEpilogMarker.is_valid` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_يبيلوج_ماركير_ينيتياليز` | `pefile.PrologEpilogOpEpilogMarker.initialize` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_يس_فاليد` | `pefile.PrologEpilogOp.is_valid` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وب_ينيتياليز` | `pefile.PrologEpilogOp.initialize` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وبس_فاكتوري` | `pefile.PrologEpilogOpsFactory` | دالة |
| `بي_إي_فايل_برولوج_يبيلوج_وبس_فاكتوري_إنشاء` | `pefile.PrologEpilogOpsFactory.create` | دالة |
| `بي_إي_فايل_بوير_من_تو` | `pefile.power_of_two` | دالة |
| `بي_إي_فايل_بيانات_كونتينير` | `pefile.DataContainer` | دالة |
| `بي_إي_فايل_تلس_بيانات` | `pefile.TlsData` | دالة |
| `بي_إي_فايل_تو_وي_قاموس` | `pefile.two_way_dict` | دالة |
| `بي_إي_فايل_جلب_سوبلانج_اسم_فور_لانج` | `pefile.get_sublang_name_for_lang` | دالة |
| `بي_إي_فايل_حمّل_إعداد_بيانات` | `pefile.LoadConfigData` | دالة |
| `بي_إي_فايل_ديبوج_بيانات` | `pefile.DebugData` | دالة |
| `بي_إي_فايل_ديناميك_ريلوكاتيون_بيانات` | `pefile.DynamicRelocationData` | دالة |
| `بي_إي_فايل_ريتريف_أعلام` | `pefile.retrieve_flags` | دالة |
| `بي_إي_فايل_ريساورك_بيانات_ينتري_بيانات` | `pefile.ResourceDataEntryData` | دالة |
| `بي_إي_فايل_ريساورك_دير_بيانات` | `pefile.ResourceDirData` | دالة |
| `بي_إي_فايل_ريساورك_دير_ينتري_بيانات` | `pefile.ResourceDirEntryData` | دالة |
| `بي_إي_فايل_ريلوكاتيون_بيانات` | `pefile.RelocationData` | دالة |
| `بي_إي_فايل_ستروكتور` | `pefile.Structure` | دالة |
| `بي_إي_فايل_ستروكتور_جلب_فيلد_ابسولوت_وفسيت` | `pefile.Structure.get_field_absolute_offset` | دالة |
| `بي_إي_فايل_ستروكتور_جلب_فيلد_ريلاتيف_وفسيت` | `pefile.Structure.get_field_relative_offset` | دالة |
| `بي_إي_فايل_ستروكتور_جلب_ملف_وفسيت` | `pefile.Structure.get_file_offset` | دالة |
| `بي_إي_فايل_ستروكتور_سيزيوف` | `pefile.Structure.sizeof` | دالة |
| `بي_إي_فايل_ستروكتور_ضبط_ملف_وفسيت` | `pefile.Structure.set_file_offset` | دالة |
| `بي_إي_فايل_ستروكتور_فرّغ` | `pefile.Structure.dump` | دالة |
| `بي_إي_فايل_ستروكتور_فرّغ_قاموس` | `pefile.Structure.dump_dict` | دالة |
| `بي_إي_فايل_ستروكتور_كل_زيرويس` | `pefile.Structure.all_zeroes` | دالة |
| `بي_إي_فايل_ستروكتور_ويث_بيتفيلدس` | `pefile.StructureWithBitfields` | دالة |
| `بي_إي_فايل_ستروكتور_ويث_بيتفيلدس_فرّغ` | `pefile.StructureWithBitfields.dump` | دالة |
| `بي_إي_فايل_ستروكتور_ويث_بيتفيلدس_فرّغ_قاموس` | `pefile.StructureWithBitfields.dump_dict` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور` | `pefile.SectionStructure` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_بوينتير_إلى_راو_بيانات_ادج` | `pefile.SectionStructure.get_PointerToRawData_adj` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_بيانات` | `pefile.SectionStructure.get_data` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_رفا_فروم_وفسيت` | `pefile.SectionStructure.get_rva_from_offset` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_فيرتوال_ادريس_ادج` | `pefile.SectionStructure.get_VirtualAddress_adj` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_هاش_شا_1` | `pefile.SectionStructure.get_hash_sha1` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_هاش_شا_256` | `pefile.SectionStructure.get_hash_sha256` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_هاش_شا_512` | `pefile.SectionStructure.get_hash_sha512` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_هاش_مد_5` | `pefile.SectionStructure.get_hash_md5` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_وفسيت_فروم_رفا` | `pefile.SectionStructure.get_offset_from_rva` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_جلب_ينتروبي` | `pefile.SectionStructure.get_entropy` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_يحتوي` | `pefile.SectionStructure.contains` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_يحتوي_رفا` | `pefile.SectionStructure.contains_rva` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_يحتوي_وفسيت` | `pefile.SectionStructure.contains_offset` | دالة |
| `بي_إي_فايل_سيكتيون_ستروكتور_ينتروبي_H` | `pefile.SectionStructure.entropy_H` | دالة |
| `بي_إي_فايل_ضبط_أعلام` | `pefile.set_flags` | دالة |
| `بي_إي_فايل_ضبط_فورمات` | `pefile.set_format` | دالة |
| `بي_إي_فايل_عدد_زيرويس` | `pefile.count_zeroes` | دالة |
| `بي_إي_فايل_فرّغ` | `pefile.Dump` | دالة |
| `بي_إي_فايل_فرّغ_أضف` | `pefile.Dump.add` | دالة |
| `بي_إي_فايل_فرّغ_أضف_أسطر` | `pefile.Dump.add_lines` | دالة |
| `بي_إي_فايل_فرّغ_أضف_سطر` | `pefile.Dump.add_line` | دالة |
| `بي_إي_فايل_فرّغ_أضف_نيولين` | `pefile.Dump.add_newline` | دالة |
| `بي_إي_فايل_فرّغ_أضف_هيدير` | `pefile.Dump.add_header` | دالة |
| `بي_إي_فايل_فرّغ_جلب_نص` | `pefile.Dump.get_text` | دالة |
| `بي_إي_فايل_فونكتيون_وفيريد_بيانات` | `pefile.FunctionOverrideData` | دالة |
| `بي_إي_فايل_فونكتيون_وفيريد_ديناميك_ريلوكاتيون_بيانات` | `pefile.FunctionOverrideDynamicRelocationData` | دالة |
| `بي_إي_فايل_مين` | `pefile.main` | دالة |
| `بي_إي_فايل_ونويند_معلومات` | `pefile.UnwindInfo` | دالة |
| `بي_إي_فايل_ونويند_معلومات_جلب_تشينيد_فونكتيون_ينتري` | `pefile.UnwindInfo.get_chained_function_entry` | دالة |
| `بي_إي_فايل_ونويند_معلومات_سيزيوف` | `pefile.UnwindInfo.sizeof` | دالة |
| `بي_إي_فايل_ونويند_معلومات_ضبط_تشينيد_فونكتيون_ينتري` | `pefile.UnwindInfo.set_chained_function_entry` | دالة |
| `بي_إي_فايل_ونويند_معلومات_فرّغ` | `pefile.UnwindInfo.dump` | دالة |
| `بي_إي_فايل_ونويند_معلومات_فرّغ_قاموس` | `pefile.UnwindInfo.dump_dict` | دالة |
| `بي_إي_فايل_ونويند_معلومات_ونباك_ين_ستاجيس` | `pefile.UnwindInfo.unpack_in_stages` | دالة |
| `بي_إي_فايل_ونيكود_نص_غلاف_بوست_بروسيسور` | `pefile.UnicodeStringWrapperPostProcessor` | دالة |
| `بي_إي_فايل_ونيكود_نص_غلاف_بوست_بروسيسور_اسك_ونيكود_16` | `pefile.UnicodeStringWrapperPostProcessor.ask_unicode_16` | دالة |
| `بي_إي_فايل_ونيكود_نص_غلاف_بوست_بروسيسور_جلب_باسكال_16_طول` | `pefile.UnicodeStringWrapperPostProcessor.get_pascal_16_length` | دالة |
| `بي_إي_فايل_ونيكود_نص_غلاف_بوست_بروسيسور_جلب_رفا` | `pefile.UnicodeStringWrapperPostProcessor.get_rva` | دالة |
| `بي_إي_فايل_ونيكود_نص_غلاف_بوست_بروسيسور_ديكود` | `pefile.UnicodeStringWrapperPostProcessor.decode` | دالة |
| `بي_إي_فايل_ونيكود_نص_غلاف_بوست_بروسيسور_ريندير_باسكال_16` | `pefile.UnicodeStringWrapperPostProcessor.render_pascal_16` | دالة |
| `بي_إي_فايل_ونيكود_نص_غلاف_بوست_بروسيسور_ريندير_ونيكود_16` | `pefile.UnicodeStringWrapperPostProcessor.render_unicode_16` | دالة |
| `بي_إي_فايل_ونيكود_نص_غلاف_بوست_بروسيسور_ينفاليدات` | `pefile.UnicodeStringWrapperPostProcessor.invalidate` | دالة |
| `بي_إي_فايل_يس_فاليد_دوس_فيلينام` | `pefile.is_valid_dos_filename` | دالة |
| `بي_إي_فايل_يكسبورت_بيانات` | `pefile.ExportData` | دالة |
| `بي_إي_فايل_يكسبورت_دير_بيانات` | `pefile.ExportDirData` | دالة |
| `بي_إي_فايل_يكسيبتيونس_دير_ينتري_بيانات` | `pefile.ExceptionsDirEntryData` | دالة |
| `بي_إي_فايل_يمبورت_بيانات` | `pefile.ImportData` | دالة |
| `بي_إي_فايل_يمبورت_ديسك_بيانات` | `pefile.ImportDescData` | دالة |
| `بي_إي_فايل_IMAGE_DOSZM_سيجناتور` | `pefile.IMAGE_DOSZM_SIGNATURE` | ثابت |
| `بي_إي_فايل_IMAGE_DOS_سيجناتور` | `pefile.IMAGE_DOS_SIGNATURE` | ثابت |
| `بي_إي_فايل_IMAGE_LE_سيجناتور` | `pefile.IMAGE_LE_SIGNATURE` | ثابت |
| `بي_إي_فايل_IMAGE_LX_سيجناتور` | `pefile.IMAGE_LX_SIGNATURE` | ثابت |
| `بي_إي_فايل_IMAGE_NE_سيجناتور` | `pefile.IMAGE_NE_SIGNATURE` | ثابت |
| `بي_إي_فايل_IMAGE_NT_سيجناتور` | `pefile.IMAGE_NT_SIGNATURE` | ثابت |
| `بي_إي_فايل_IMAGE_TE_سيجناتور` | `pefile.IMAGE_TE_SIGNATURE` | ثابت |
| `بي_إي_فايل_IMAGE_ترتيبي_FLAG` | `pefile.IMAGE_ORDINAL_FLAG` | ثابت |
| `بي_إي_فايل_IMAGE_ترتيبي_فلاج64` | `pefile.IMAGE_ORDINAL_FLAG64` | ثابت |
| `بي_إي_فايل_IMAGE_نومبيروف_ديريكتوري_ينتريس` | `pefile.IMAGE_NUMBEROF_DIRECTORY_ENTRIES` | ثابت |
| `بي_إي_فايل_MAX_DLL_طول` | `pefile.MAX_DLL_LENGTH` | ثابت |
| `بي_إي_فايل_MAX_ريساورك_DEPTH` | `pefile.MAX_RESOURCE_DEPTH` | ثابت |
| `بي_إي_فايل_MAX_ريساورك_ينتريس` | `pefile.MAX_RESOURCE_ENTRIES` | ثابت |
| `بي_إي_فايل_MAX_سيكتيونس` | `pefile.MAX_SECTIONS` | ثابت |
| `بي_إي_فايل_MAX_سيمبول_NAME_طول` | `pefile.MAX_SYMBOL_NAME_LENGTH` | ثابت |
| `بي_إي_فايل_MAX_سيمبول_يكسبورت_COUNT` | `pefile.MAX_SYMBOL_EXPORT_COUNT` | ثابت |
| `بي_إي_فايل_MAX_نص_طول` | `pefile.MAX_STRING_LENGTH` | ثابت |
| `بي_إي_فايل_MAX_يمبورت_NAME_طول` | `pefile.MAX_IMPORT_NAME_LENGTH` | ثابت |
| `بي_إي_فايل_MAX_يمبورت_سيمبولس` | `pefile.MAX_IMPORT_SYMBOLS` | ثابت |
| `بي_إي_فايل_MIN_VALID_FILE_اليجنمينت` | `pefile.MIN_VALID_FILE_ALIGNMENT` | ثابت |
| `بي_إي_فايل_UWOP_ALLOC_LARGE` | `pefile.UWOP_ALLOC_LARGE` | ثابت |
| `بي_إي_فايل_UWOP_ALLOC_SMALL` | `pefile.UWOP_ALLOC_SMALL` | ثابت |
| `بي_إي_فايل_UWOP_PUSH_ماتشفرام` | `pefile.UWOP_PUSH_MACHFRAME` | ثابت |
| `بي_إي_فايل_UWOP_PUSH_نونفول` | `pefile.UWOP_PUSH_NONVOL` | ثابت |
| `بي_إي_فايل_UWOP_SAVE_كسم128` | `pefile.UWOP_SAVE_XMM128` | ثابت |
| `بي_إي_فايل_UWOP_SAVE_كسم128_FAR` | `pefile.UWOP_SAVE_XMM128_FAR` | ثابت |
| `بي_إي_فايل_UWOP_SAVE_نونفول` | `pefile.UWOP_SAVE_NONVOL` | ثابت |
| `بي_إي_فايل_UWOP_SAVE_نونفول_FAR` | `pefile.UWOP_SAVE_NONVOL_FAR` | ثابت |
| `بي_إي_فايل_UWOP_SET_FPREG` | `pefile.UWOP_SET_FPREG` | ثابت |
| `بي_إي_فايل_UWOP_يبيلوج` | `pefile.UWOP_EPILOG` | ثابت |
| `بي_إي_فايل_ستروكتور_ويث_بيتفيلدس_BTF_NAME_IDX` | `pefile.StructureWithBitfields.BTF_NAME_IDX` | ثابت |
| `بي_إي_فايل_ستروكتور_ويث_بيتفيلدس_BTF_بيتكنت_IDX` | `pefile.StructureWithBitfields.BTF_BITCNT_IDX` | ثابت |
| `بي_إي_فايل_ستروكتور_ويث_بيتفيلدس_CF_TYPE_IDX` | `pefile.StructureWithBitfields.CF_TYPE_IDX` | ثابت |
| `بي_إي_فايل_ستروكتور_ويث_بيتفيلدس_CF_سوبفلد_IDX` | `pefile.StructureWithBitfields.CF_SUBFLD_IDX` | ثابت |
| `بي_إي_فايل_سيكتور_SIZE` | `pefile.SECTOR_SIZE` | ثابت |
| `بي_إي_فايل_وبتيونال_هيدير_MAGIC_PE` | `pefile.OPTIONAL_HEADER_MAGIC_PE` | ثابت |
| `بي_إي_فايل_وبتيونال_هيدير_MAGIC_PE_PLUS` | `pefile.OPTIONAL_HEADER_MAGIC_PE_PLUS` | ثابت |
