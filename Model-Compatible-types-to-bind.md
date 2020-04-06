SimpleObjectProperty.class, (List) Arrays.asList(ITModel.class, TEntity.class, ITFileEntity.class, ITFileModel.class, ITEntity.class, Color.class, Object.class, Date.class, byte[].class, BigDecimal.class, BigInteger.class, File.class));
		compatibleTypes.put(SimpleStringProperty.class, (List) Arrays.asList(String.class, Character.class, Long.class, Integer.class, Double.class, BigDecimal.class, BigInteger.class));
		compatibleTypes.put(SimpleDoubleProperty.class, (List) Arrays.asList(Double.class, BigDecimal.class));
		compatibleTypes.put(SimpleBooleanProperty.class, (List) Arrays.asList(Boolean.class, String.class));
		compatibleTypes.put(SimpleIntegerProperty.class, (List) Arrays.asList(Integer.class));
		compatibleTypes.put(SimpleLongProperty.class, (List) Arrays.asList(Long.class));
		compatibleTypes.put(SimpleFloatProperty.class, (List) Arrays.asList(Float.class));
		compatibleTypes.put(TSimpleFileEntityProperty.class, (List) Arrays.asList(ITFileEntity.class));
		compatibleTypes.put(TSimpleFileModelProperty.class, (List) Arrays.asList(ITFileModel.class));
		
		compatibleTypes.put(ITObservableList.class, (List) Arrays.asList(List.class, ArrayList.class));
		compatibleTypes.put(TSimpleObservableList.class, (List) Arrays.asList(List.class, ArrayList.class));
		compatibleTypes.put(ObservableList.class, (List) Arrays.asList(List.class, ArrayList.class));		
		compatibleTypes.put(ObservableSet.class, (List) Arrays.asList(Set.class, HashSet.class));
		compatibleTypes.put(ObservableMap.class, (List) Arrays.asList(Map.class, HashMap.class));
		
		compatibleTypes.put(SimpleListProperty.class, (List) Arrays.asList(List.class, ArrayList.class));		
		compatibleTypes.put(SimpleSetProperty.class, (List) Arrays.asList(Set.class, HashSet.class));
		compatibleTypes.put(SimpleMapProperty.class, (List) Arrays.asList(Map.class, HashMap.class));