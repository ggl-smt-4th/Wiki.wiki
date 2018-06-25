对内容感兴趣的，最后有视频链接

## Code Style

1. 顶级声明两行间隔，方法一行，stub 申明可省略

    ```
    contract A {
        function spam() public;
        function ham() public;
    }


    contract B is A {
        function spam() public {
            ...
        }

        function ham() public {
            ...
        }
    }
    ```

2. 长函数名

    ```
    thisFunctionCallIsReallyLong(
        longArgument1,
        longArgument2,
        longArgument3
    );
    ```

    3. 空格

        * no space before parenthesis, brackets or braces
        * no space before comma, semicolon
        * one space between operator

    ```
    spam(ham[1], Coin({name: "ham"}));
    ```

4. 一致性

    除非有足够的理由，否则保持一致

    ```
    require( msg.sender == curAddr );
    require( curAddr != 0x0);
    require( hasEnoughFund() ) ;
    uint newDay = lastPayday + payDuration;
    assert(newDay<now);
    ```

## Lesson 1

1. updateEmployeeAddress / updateEmployeeSalary

```
function doUpdateEmployee(address newAddress, uint newSalary) internal {

    uint preLastPayday = lastPayday;
    uint lastEmployee = employee;
    uint lastSalary = salary;

    // 把所有内部状态改写之后，再去调用外部状态（比如转账）
    employee = newAddress;
    salary = newSalary;
    lastPayday = now;

    if (lastEmployee != 0x0) {
        uint payment = lastSalary * (now - preLastPayday) / payDuration;
        lastEmployee.transfer(payment);
    }
}

function updateEmployeeAddress(address newAddress) public {
    require(msg.sender == owner);
    require(newAddress != employee);

    doUpdateEmployee(newAddress, salary);
}

function updateEmployeeSalary(uint newSalary) public {
    require(msg.sender == owner);
    require(newSalary > 0);
    newSalary = newSalary * 1 ether;
    require(newSalary != salary);

    doUpdateEmployee(employee, newSalary);
}
```


## Lesson 2

```
function _findEmployee(address employeeId) private view returns (int) {
    for (uint i = 0; i < employees.length; i++) {
        if (employees[i].id == employeeId) {
            return int(i);
        }
    }
    return - 1;
}

function updateEmployee(address employeeAddress, uint salary) public {
    require(msg.sender == owner);
    int index = _findEmployee(employeeAddress);
    assert(index > - 1);

    uint employeeIndex = uint(index);
    _partialPaid(employeeIndex);

    uint oldSalary = employees[employeeIndex].salary;
    salary = salary * 1 ether;
    employees[employeeIndex].salary = salary;
    employees[employeeIndex].lastPayday = now;

    totalSalary += salary - oldSalary;
}
```

## 项目结构

1. docker vs 虚拟机

    > Windows，先装一个 Ubuntu

2. 本地测试和运行


Youtube 视频: https://youtu.be/mlayIsixscw
