## **🎨 Basic Workflows**
### Manual Path (Long)
```mermaid
graph LR
  A[JPG] --> B[picsvg.com]
  B --> C[Inkscape]
  C --> D[jscut.org]
  D --> E[OpenBuilds]
```

### Automated Path (Short)
```bash
python software/utlis/image_to_svg_converter.py -i my_image.jpg
python software/gcode_generator.py
```