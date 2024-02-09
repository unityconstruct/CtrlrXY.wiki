# Lua Methods & Calls

### CtrlrModulator: CtrlrLuaModulator.cpp

```cpp
class_<CtrlrModulator, CtrlrLuaObject>("CtrlrModulator")
```

| method | call |
| - | - |
| getValue | CtrlrModulator::getModulatorValue |
| setValue | (CtrlrModulator::*)(const int, const bool))&CtrlrModulator::setValue |
| setValue | (CtrlrModulator::*)(const int, const bool, const bool))&CtrlrModulator::setValue |
| setValueMapped | CtrlrModulator::setValueMapped |
| setValueMapped | CtrlrModulator::setValueMappedCompat |
| setValueNonMapped | CtrlrModulator::setValueNonMapped |
| getVstIndex | CtrlrModulator::getVstIndex |
| getMaxModulatorValue | CtrlrModulator::getMaxModulatorValue |
| getMaxMapped | CtrlrModulator::getMaxMapped |
| getMaxNonMapped | CtrlrModulator::getMaxNonMapped |
| getMinMapped | CtrlrModulator::getMinMapped |
| getMinNonMapped | CtrlrModulator::getMinNonMapped |
| getMinModulatorValue | CtrlrModulator::getMinModulatorValue |
| getComponent | CtrlrModulator::getComponent |
| getRestoreState | CtrlrModulator::getRestoreState |
| isRestoring | CtrlrModulator::getRestoreState |
| setRestoreState | CtrlrModulator::setRestoreState |
| getMidiMessage | CtrlrModulator::getMidiMessagePtr |
| getName | CtrlrModulator::getName |
| getValueMapped | CtrlrModulator::getValueMapped |
| getValueNonMapped | CtrlrModulator::getValueNonMapped |
| getModulatorValue | CtrlrModulator::getModulatorValue |
| setModulatorValue | CtrlrModulator::setModulatorValue |
| getLuaName | CtrlrModulator::getName |
| getModulatorName | CtrlrModulator::getName |

### CtrlrLuaMultiTimer: CtrlrLuaMultiTimer.cpp

```cpp
class_<CtrlrLuaMultiTimer>("CtrlrLuaMultiTimer")
```

| method | call |
| - | - |
| setCallback | CtrlrLuaMultiTimer::setCallback |
| startTimer | CtrlrLuaMultiTimer::startTimer |
| isRegistered | CtrlrLuaMultiTimer::isRegistered |
| stopTimer | CtrlrLuaMultiTimer::stopTimer |
| isTimerRunning | CtrlrLuaMultiTimer::isTimerRunning |
| getTimerInterval | CtrlrLuaMultiTimer::getTimerInterval |

### CtrlrLuaObject: CtrlrLuaObject.cpp

```cpp
class_<CtrlrLuaObject>("CtrlrLuaObject")
```

| method | call |
| - | - |
| getPropertyInt | CtrlrLuaObject::getPropertyInt |
| getPropertyDouble | CtrlrLuaObject::getPropertyDouble |
| getPropertyString | CtrlrLuaObject::getPropertyString |
| setPropertyInt | CtrlrLuaObject::setPropertyInt |
| setPropertyColour | CtrlrLuaObject::setPropertyColour |
| setPropertyDouble | CtrlrLuaObject::setPropertyDouble |
| setPropertyString | CtrlrLuaObject::setPropertyString |
| removeProperty | CtrlrLuaObject::removeProperty |
| setProperty | (CtrlrLuaObject::*)(const Identifier &, const var &, const bool))&CtrlrLuaObject::setProperty |
| getProperty | CtrlrLuaObject::getProperty |
| getObjectTree | CtrlrLuaObject::getObjectTree |

### CtrlrLuaPanel: CtrlrLuaPanel.cpp

```cpp
class_<CtrlrPanel, CtrlrLuaObject>("CtrlrPanel")
```

| method | call |
| - | - |
| getModulatorByName | CtrlrPanel::getModulator |
| getModulator | CtrlrPanel::getModulator |
| getModulatorByIndex | CtrlrPanel::getModulatorByIndex |
| getNumModulators | CtrlrPanel::getNumModulators |
| sendMidiMessageNow | (CtrlrPanel::*)(CtrlrMidiMessage &)) &CtrlrPanel::sendMidiNow |
| sendMidi | (CtrlrPanel::*)(CtrlrMidiMessage &, double)) &CtrlrPanel::sendMidi |
| getPanelEditor | CtrlrPanel::getPanelEditor |
| getRestoreState | CtrlrPanel::getRestoreState |
| getBootstrapState | CtrlrPanel::getBootstrapState |
| isRestoring | CtrlrPanel::getRestoreState |
| setRestoreState | CtrlrPanel::setRestoreState |
| getComponent | CtrlrPanel::getComponent |
| getGlobalVariable | CtrlrPanel::getGlobalVariable |
| setGlobalVariable | CtrlrPanel::setGlobalVariable |
| getCanvas | CtrlrPanel::getCanvas |
| getWaveformComponent | CtrlrPanel::getWaveformComponent |
| getWaveform | CtrlrPanel::getWaveformComponent |
| getLabelComponent | CtrlrPanel::getLabelComponent |
| getLabel | CtrlrPanel::getLabelComponent |
| getToggleButtonComponent | CtrlrPanel::getToggleButtonComponent |
| getToggleButton | CtrlrPanel::getToggleButtonComponent |
| getImageButtonComponent | CtrlrPanel::getImageButtonComponent |
| getImageButton | CtrlrPanel::getImageButtonComponent |
| getButtonComponent | CtrlrPanel::getButtonComponent |
| getButton | CtrlrPanel::getButtonComponent |
| getComboComponent | CtrlrPanel::getComboComponent |
| getCombo | CtrlrPanel::getComboComponent |
| getListBoxComponent | CtrlrPanel::getListBoxComponent |
| getListBox | CtrlrPanel::getListBoxComponent |
| getFileListBoxComponent | CtrlrPanel::getFileListBoxComponent |
| getFileListBox | CtrlrPanel::getFileListBoxComponent |
| getSliderComponent | CtrlrPanel::getSliderComponent |
| getSlider | CtrlrPanel::getSliderComponent |
| getFixedImageSliderComponent | CtrlrPanel::getFixedImageSliderComponent |
| getFixedImageSlider | CtrlrPanel::getFixedImageSliderComponent |
| getFixedSliderComponent | CtrlrPanel::getFixedSliderComponent |
| getFixedSlider | CtrlrPanel::getFixedSliderComponent |
| getImageSliderComponent | CtrlrPanel::getImageSliderComponent |
| getImageSlider | CtrlrPanel::getImageSliderComponent |
| getModulatorWithProperty | (CtrlrModulator *(CtrlrPanel::*)(const String &, const int)) &CtrlrPanel::getModulatorWithProperty |
| getModulatorWithProperty | (CtrlrModulator *(CtrlrPanel::*)(const String &, const String &)) &CtrlrPanel::getModulatorWithProperty |
| getModulatorsWithProperty | CtrlrPanel::getModulatorsWithPropertyLua |
| getModulatorsWildcard | (luabind::object (CtrlrPanel::*)(const String &, const bool))&CtrlrPanel::getModulatorsWildcardLua |
| getModulatorsWildcard | (luabind::object (CtrlrPanel::*)(const String &, const String &, const bool))&CtrlrPanel::getModulatorsWildcardLua |
| getInputComparator | CtrlrPanel::getInputComparator |
| getModulatorValuesAsData | CtrlrPanel::getModulatorValuesAsData |
| setModulatorValuesFromData | CtrlrPanel::setModulatorValuesFromData |
| getLibrary | CtrlrPanel::getCtrlrMIDILibrary |
| getCtrlrMIDILibrary | CtrlrPanel::getCtrlrMIDILibrary |

### CtrlrPanel::CtrlrPanelFileType Enum

- CtrlrPanelFileType

| id | value|
| - | - |
| PanelFileXML | 0 |
| PanelFileXMLCompressed | 1 |
| PanelFileBinary | 2 |
| PanelFileBinaryCompressed | 3 |
| PanelFileExport | 4 |


### CtrlrPanelCanvas::wrapForLua : CtrlrLuaPanelCanvas.cpp

```cpp
class_<CtrlrPanelCanvas,Component>("CtrlrPanelCanvas")
```

| method | call |
| - | - |
| getLayerByName | CtrlrPanelCanvas::getLayerByName |
| getLayer | CtrlrPanelCanvas::getLayer |
| getLayerFromArray | CtrlrPanelCanvas::getLayerFromArray |
| getNumLayers | CtrlrPanelCanvas::getNumLayers |
| getLayerName | CtrlrPanelCanvas::getLayerName |

### CtrlrPanelCanvasLayer: CtrlrLuaPanelCanvasLayer.cpp

```cpp
class_<CtrlrPanelCanvasLayer, bases<Component, CtrlrLuaObject> >("CtrlrPanelCanvasLayer")
```
| method 
| - | - |
| moveUp | CtrlrPanelCanvasLayer::moveUp |
| moveDown | CtrlrPanelCanvasLayer::moveDown |

### CtrlrPanelEditor: CtrlrLuaPanelEditor.cpp

```cpp
class_<CtrlrPanelEditor, CtrlrLuaObject>("CtrlrPanelEditor")
```

| method | call |
| - | - |
| getWidth | CtrlrPanelEditor::getWidth |
| getHeight | CtrlrPanelEditor::getHeight |
| getCanvas | CtrlrPanelEditor::getCanvas |

### CtrlrLuaUtils: CtrlrLuaUtils.cpp

```cpp
class_<CtrlrLuaUtils>("CtrlrLuaUtils")
```

| method | call |
| - | - |
| unpackDsiData | CtrlrLuaUtils::unpackDsiData, adopt(result) |
| packDsiData | CtrlrLuaUtils::packDsiData, adopt(result) |
| warnWindow | CtrlrLuaUtils::warnWindow |
| infoWindow | CtrlrLuaUtils::infoWindow |
| questionWindow | CtrlrLuaUtils::questionWindow |
| openFileWindow | CtrlrLuaUtils::openFileWindow |
| saveFileWindow | CtrlrLuaUtils::saveFileWindow |
| getDirectoryWindow | CtrlrLuaUtils::getDirectoryWindow |
| askForTextInputWindow | CtrlrLuaUtils::askForTextInputWindow |
| getMidiInputDevices | CtrlrLuaUtils::getMidiInputDevices |
| getMidiOutputDevices | CtrlrLuaUtils::getMidiOutputDevices |
