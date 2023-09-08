# Filtering Data
### Description
- You may use `st.multiselect`, `st.radio`, `st.selectbox`, and other fields to give filter options to the users.
- Whenever the value of a field changes, Streamlit reruns the source code of that page, so the filters will reflect.
- Just add cases to filter the data frame accordingly based on the field values.
### Example
For example, we have the following data frame stored in `colors_df`:<br>
Color, Type, Hex<br>
Red, Primary, #ff0000<br>
Yellow, Primary, #FFFF00<br>
Blue, Primary, #0000FF<br>
Orange, Secondary, #FF6600<br>
Green, Secondary, #00FF00<br>
Purple, Secondary, #6600FF<br>
Black, Primary, #000000<br>
White, Primary, #FFFFFF<br>
```
type_filter = st.multiselect(label="Filter by Type", options=colors_df["Type"].unique())
if type_filter: colors_df_filtered = colors_df[colors_df["Type"].isin(type_filter)]
else: colors_df_filtered = colors_df.copy()
st.dataframe(colors_df_filtered)
```

# Session State

# Optimizing Performance