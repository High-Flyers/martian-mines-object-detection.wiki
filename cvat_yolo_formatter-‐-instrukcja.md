cvat_yolo_formatter to skrypt formatujący dane wyeksportowane z CVAT na format gotowy do trenowania za pomocą YOLO.

Format wyeksportowany z CVAT powinien wyglądać jak poniżej:
```
.
├── obj_train_data
│   ├── frame_000000.txt
│   ├── frame_000001.txt
│   ├── frame_000002.txt
│   ├── frame_000003.txt
│   ├── frame_000004.txt
│   ├── frame_000005.txt
|   ...
│   └── frame_014155.txt
├── obj.data
├── obj.names
└── train.txt
```

Skrypt wymaga podania danych wejściowych w linii polecenia:
- `--video` - ścieżka do katalogu zawierającego pliki wideo, na podstawie których powstawały annotacje w CVAT
- `--cvat` - ścieżka do katalogu zawierającego dane wyeksportowane z CVAT (struktura powinna się zgadzać z tą pokazaną powyżej)
- `--output` - ścieżka do katalogu wyjściowego, w którym znajdą się odpowiednio sformatowane dane

Przykład użycia skryptu:
```
python -m cvat_yolo_formatter --video ~/path/to/video/dir/ --cvat ~/path/to/cvat/dir --output ~/path/to/output/dir
```

W efekcie powstaje katalog o poniższej strukturze:
```
TODO
```