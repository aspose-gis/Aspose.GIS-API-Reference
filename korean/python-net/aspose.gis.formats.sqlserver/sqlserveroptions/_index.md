---
title: "SqlServerOptions 클래스"
type: docs
weight: 20
url: /ko/python-net/aspose.gis.formats.sqlserver/sqlserveroptions/
---

**Summary:** Driver-specific options for SqlServer format.<br/>            At the moment, the driver provides no customizable options.

**Module:** [aspose.gis.formats.sqlserver](/psd/python-net/aspose.gis.formats.sqlserver/)

**Full Name:** aspose.gis.formats.sqlserver.SqlServerOptions

**Inheritance:** DatabaseDriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **설명** |
| :- | :- |
| [SqlServerOptions()](#SqlServerOptions__1) | 새 인스턴스를 생성합니다. |
## **Properties**
| **Name** | **Type** | **Access** | **설명** |
| :- | :- | :- | :- |
| close_linear_ring | bool | r/w | 각 기하학에서 닫히지 않은 [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/)을 닫을지 여부를 결정합니다. 기본값은 <see langword=\"false\" />입니다. |
| create_midpoints | bool | r/w | 각 기하학 세그먼트의 중간에 새로운 점을 추가할지 여부를 결정합니다. 기본값은 <see langword=\"false\" />입니다. |
| delete_near_points | bool | r/w | 각 기하학에서 근접한 점을 삭제할지 여부를 결정합니다. 기본값은 <see langword=\"false\" />입니다. |
| delete_near_points_distance | double | r/w | 거리 를 결정합니다 [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/). 기본값은 <see langword="0" />입니다. |
| linearization_tolerance | double | r/w | 곡선 지오메트리를 선형화하는 데 사용할 허용오차입니다. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | A [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)가 M 좌표에 적용됩니다<br/>            지오메트리가 [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)에 추가되거나 해당 [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)에서 읽어올 때.<br/>            기본값은 [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)입니다. |
| simplify_segments | bool | r/w | 각 지오메트리에서 동일한 세그먼트에 있는 점을 삭제할지 여부를 결정합니다. 기본값은 <see langword="false" />입니다. |
| simplify_segments_distance | double | r/w | 거리 를 결정합니다 [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/). 기본값은 <see langword="0" />입니다. |
| spatial_reference_system_mode | [SpatialReferenceSystemMode](/psd/python-net/aspose.gis/spatialreferencesystemmode) | r/w | 알 수 없는 기하 도형의 데이터베이스에 대한 SRS를 레이어에 추가할 때 처리하는 방식을 결정합니다.<br/>            기본값은 [SpatialReferenceSystemMode.THROW_EXCEPTION](/psd/python-net/aspose.gis/spatialreferencesystemmode/)입니다. |
| validate_geometries_on_write | bool | r/w | 지오메트리가 레이어에 추가될 때 검증해야 하는지 여부를 결정합니다.<br/>            <see langword="true" /> 로 설정하면, [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/)이 레이어에 추가될 때 각 지오메트리마다 호출되고, 검증에 실패하면 ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/)이 <see langword="false" />), [GisException](/psd/python-net/aspose.gis/gisexception/)이 발생합니다. |
| write_polygons_as_lines | bool | r/w | 폴리곤 또는 멀티폴리곤을 라인스트링으로 변환하는 것이 허용되는지 여부를 결정합니다. 기본값은 <see langword="false" />입니다. |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | A [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)가 X 및 Y 좌표에 적용됩니다<br/>            지오메트리가 [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)에 추가되거나 해당 [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)에서 읽어올 때.<br/>            기본값은 [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)입니다. |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | A [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)가 Z 좌표에 적용됩니다<br/>            지오메트리가 [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)에 추가되거나 해당 [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)에서 읽어올 때.<br/>            기본값은 [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)입니다. |


### Constructor: SqlServerOptions() {#SqlServerOptions__1}


```
 SqlServerOptions() 
```

새 인스턴스를 생성합니다.

