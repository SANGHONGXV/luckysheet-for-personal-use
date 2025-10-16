# checkDataVerification 方法技术文档

## 方法概述

`checkDataVerification` 是 Luckysheet 提供的一个全局 API 方法，用于检查指定工作表中所有设置了数据验证规则的单元格是否通过验证。该方法通过遍历工作表中的数据验证规则，对每个设置了规则的单元格进行验证，并返回验证结果。

## 方法签名

```javascript
export function checkDataVerification(options = {})
```

## 参数说明

方法接受一个可选的 `options` 对象作为参数，包含以下属性：

| 参数名 | 类型 | 默认值 | 说明 |
|-------|------|-------|------|
| order | Number | 当前活动工作表索引 | 要检查的数据表索引 |
| returnFirstFailure | Boolean | true | 是否在发现第一个验证失败时就返回结果，设置为 true 可以提高性能 |

## 返回值

方法返回一个对象，包含以下属性：

| 属性名 | 类型 | 说明 |
|-------|------|------|
| isValid | Boolean | 验证是否全部通过，true 表示所有设置了规则的单元格都通过验证，false 表示存在验证失败的单元格 |
| failures | Array | 包含所有验证失败的单元格信息的数组 |
| firstFailure | Object/Null | 第一个验证失败的单元格信息，如果所有单元格都通过验证则为 null |

每个失败单元格的信息对象包含以下属性：

| 属性名 | 类型 | 说明 |
|-------|------|------|
| row | Number | 失败单元格的行号 |
| column | Number | 失败单元格的列号 |
| value | Any | 失败单元格的当前值 |
| rule | Object | 该单元格的数据验证规则对象 |

## 实现原理

1. **获取参数与数据**：从传入的 options 中解构参数，并获取指定工作表的数据
2. **规则遍历**：直接遍历工作表的 `dataVerification` 对象中的所有验证规则
3. **单元格定位**：通过规则键（ruleKey）解析出单元格的行号和列号
4. **数据获取**：根据行号和列号从工作表数据中查找对应的单元格值
5. **验证执行**：调用 `dataVerificationCtrl.validateCellData` 方法对单元格值进行验证
6. **结果收集**：收集验证失败的单元格信息，并根据 `returnFirstFailure` 参数决定是否在发现第一个失败时就返回
7. **结果返回**：返回包含验证结果、失败列表和首个失败信息的对象

## 核心代码逻辑

```javascript
// 直接遍历所有数据验证规则
for (let ruleKey in dataVerification) {
    let rule = dataVerification[ruleKey]
    
    // 解析规则键，获取行号和列号
    let [r, c] = ruleKey.split('_').map(Number)
    
    // 获取单元格值
    let row = data.find(item => item['r'] == r && item['c'] == c)
    let cell = row ? row['v'] : null
    let cellValue = cell ? cell.v : null
    
    // 调用validateCellData方法进行验证
    if (cellValue) {
        let isCellValid = dataVerificationCtrl.validateCellData(cellValue, rule)
        
        if (!isCellValid) {
            // 收集验证失败的单元格信息
            let failureInfo = {
                row: r,
                column: c,
                value: cellValue,
                rule: rule
            }
            
            failures.push(failureInfo)
            
            // 如果设置了只返回第一个失败的单元格，则直接返回
            if (returnFirstFailure) {
                return {
                    isValid: false,
                    failures: failures,
                    firstFailure: failureInfo
                }
            }
        }
    }
}
```

## 使用示例

### 示例 1：检查当前活动工作表

```javascript
// 检查当前活动工作表中所有设置了数据验证规则的单元格
let result = luckysheet.checkDataVerification();

if (result.isValid) {
    console.log('所有单元格验证通过');
} else {
    console.log(`发现 ${result.failures.length} 个验证失败的单元格`);
    console.log('第一个失败的单元格:', result.firstFailure);
}
```

### 示例 2：检查指定工作表并获取所有失败信息

```javascript
// 检查索引为 1 的工作表，并获取所有验证失败的单元格信息
let result = luckysheet.checkDataVerification({
    order: 1,
    returnFirstFailure: false
});

if (!result.isValid) {
    result.failures.forEach((failure, index) => {
        console.log(`失败 ${index + 1}: 单元格(${failure.row},${failure.column}) 值: ${failure.value}`);
    });
}
```

### 示例 3：在表单提交前进行数据验证

```javascript
// 在表单提交前检查数据验证
function validateBeforeSubmit() {
    let result = luckysheet.checkDataVerification();
    
    if (!result.isValid) {
        alert(`数据验证失败，请检查单元格(${result.firstFailure.row},${result.firstFailure.column})`);
        luckysheet.selectCell(result.firstFailure.row, result.firstFailure.column); // 选中失败的单元格
        return false;
    }
    
    return true;
}
```

## 注意事项

1. 该方法只检查设置了数据验证规则的单元格，未设置规则的单元格不会被检查
2. 当 `returnFirstFailure` 设置为 true 时，方法会在发现第一个验证失败的单元格后立即返回，提高处理大量数据时的性能
3. 方法依赖于 `dataVerificationCtrl.validateCellData` 进行具体的验证逻辑，支持所有 Luckysheet 内置的数据验证类型
4. 获取单元格值的方式是通过 `data.find(item => item['r'] == r && item['c'] == c)` 查找，确保能正确获取单元格数据

## 性能优化

1. **按需检查**：只检查设置了数据验证规则的单元格，而不是遍历整个工作表
2. **提前返回**：支持配置在发现第一个失败时就返回结果，避免不必要的计算
3. **直接访问**：通过规则键直接定位到需要验证的单元格，避免全局搜索

## 版本历史

- 初始版本：实现了基于数据验证规则遍历的验证检查功能
- 当前版本：优化了单元格值获取方式，提高了数据查找的准确性