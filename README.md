# openflexo-pptx — PowerPoint technology adapter

**Status:** Active <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Reads and writes PowerPoint slideshows: slides and shapes are selected, created and played by roles.

| | |
|---|---|
| Technology | PowerPoint slideshows (.pptx), through Apache POI (XSLF) |
| Libraries | `poi-ooxml` 5.5.1, `poi` 5.5.1 |
| Family | `DOC` · `R/W` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `PowerpointSlideshowResourceFactory` (.pptx) |
| Test resource center | `http://openflexo.org/ppt-test` |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `BasicPowerpointModelSlot` | `BasicPowerpointModelSlot` | `PowerpointSlideRole`, `PowerpointShapeRole` | `AddPowerpointSlide`, `AddPowerpointShape` | `SelectPowerpointShape`, `SelectPowerpointSlide` |

## Example

From the test resource center (`TestResourceCenter/FML/PowerpointDemo.fml/PowerpointDemo.fml`):

```fml
use org.openflexo.technologyadapter.powerpoint.BasicPowerpointModelSlot as PPT;

import org.openflexo.technologyadapter.powerpoint.model.PowerpointSlideshow;
import org.openflexo.technologyadapter.powerpoint.model.PowerpointSlide;
import org.openflexo.technologyadapter.powerpoint.model.PowerpointShape;
import java.util.List;

@URI("http://openflexo.org/ppt-test/TestResourceCenter/FML/PowerpointDemo.fml")
public model PowerpointDemo {

    public PowerpointSlideshow slideshow with PPT::BasicPowerpointModelSlot();

    create(required Resource<PowerpointSlideshow> resource) {
        connect slideshow using resource;
    }

    public List<PowerpointSlide> allSlides() {
        return select PowerpointSlide from (slideshow);
    }

    public List<PowerpointShape> allShapes() {
        return select PowerpointShape from (slideshow);
    }

    public List<PowerpointShape> shapesWithText(String searched) {
        return select PowerpointShape from (slideshow) where (selected.text == searched);
    }
}
```

Scripts: `pptx-ta-test-rc/…/TestResourceCenter/AutomatedTests/`.

## Limitations (by design)

- Only OOXML `.pptx` is supported: the binary `.ppt` format (POI HSLF) was dropped on purpose.
- The shapes of a group are listed in `PowerpointShapeGroup.children`, not at the top level of the slide (nor by
  `select … from slideshow`).
- The label of a connector is a separate text box: nothing in the file links it to its connector.
- The URI of an element is built from the slide and shape identifiers of the file (PPTX-F-5): an element whose identifier
  changes is no longer found; rows, cells, paragraphs and series are designated by their index.
- FML scripts have no save directive: the save round trip is tested in Java (`PowerpointResourceRoundTripTest`).

## Modules

| Module | Content |
|---|---|
| `pptx-ta` | adapter, model slots, resources, domain model, dictionaries |
| `pptx-ta-ui` | controller, icons, module views, inspectors |
| `pptx-ta-test` | tests |
| `pptx-ta-test-rc` | test resource center |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-pptx:pptx-ta-test:cleanTest :openflexo-pptx:pptx-ta-test:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`PPTX-D-<n>`), fixed ones in [FIXED_DEFECTS.md](FIXED_DEFECTS.md).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`PPTX-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-pptx/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
