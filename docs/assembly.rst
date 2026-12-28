.. _inline-assembly:

####################
インラインアセンブリ
####################

.. index:: ! assembly, ! asm, ! evmasm

Ethereum Virtual Machineの言語に近い言語で、Solidityの文にインラインアセンブリを挟むことができます。
これにより、より細かな制御が可能となり、特にライブラリを作成して言語を拡張したり、ガス使用量を最適化したりする際に役立ちます。

Solidityのインラインアセンブリに使用される言語は :ref:`Yul <yul>` と呼ばれ、詳細はそのセクションに書かれています。
このセクションでは、インラインアセンブリのコードが周囲のSolidityコードとどのように連携するかについてのみ説明します。

.. .. warning::

..     Inline assembly is a way to access the Ethereum Virtual Machine at a low level.
..     This bypasses several important safety features and checks of Solidity.
..     You should only use it for tasks that need it, and only if you are confident with using it.

.. warning::

    インラインアセンブリは、Ethereum Virtual Machineに低レベルでアクセスする方法です。
    これは、Solidityのいくつかの重要な安全機能とチェックをバイパスします。
    必要なタスクにのみ使用し、使用に自信がある場合のみ使用してください。

.. An inline assembly block is marked by ``assembly { ... }``, where the code inside
.. the curly braces is code in the :ref:`Yul <yul>` language.

インラインアセンブリブロックは ``assembly { ... }`` で示され、中括弧内のコードは :ref:`Yul <yul>` 言語のコードです。

.. The inline assembly code can access local Solidity variables as explained below.

インラインのアセンブリコードは、以下のようにSolidityのローカル変数にアクセスできます。

.. Different inline assembly blocks share no namespace, i.e. it is not possible
.. to call a Yul function or access a Yul variable defined in a different inline assembly block.

異なるインラインアセンブリブロックは、名前空間を共有しません。
つまり、異なるインラインアセンブリブロックで定義されたYul関数を呼び出したり、Yul変数にアクセスしたりできません。

例
--

.. The following example provides library code to access the code of another contract and
.. load it into a ``bytes`` variable. This is possible with "plain Solidity" too, by using
.. ``<address>.code``. But the point here is that reusable assembly libraries can enhance the
.. Solidity language without a compiler change.

次の例では、他のコントラクトのコードにアクセスし、それを ``bytes`` 変数にロードするライブラリコードを提供しています。
これは「素のSolidity」でも ``<address>.code`` を使えば可能です。
しかし、ここでのポイントは、再利用可能なアセンブリライブラリは、コンパイラを変更することなくSolidity言語を強化できるということです。

.. code-block:: solidity

    // SPDX-License-Identifier: GPL-3.0
    pragma solidity >=0.4.16 <0.10.0;

    library GetCode {
        // This will report a warning - `at` will be promoted to reserved keyword
        function at(address addr) public view returns (bytes memory code) {
            assembly {
                // コードのサイズを取得します。これはアセンブリが必要です。
                let size := extcodesize(addr)
                // 出力バイト配列を確保します。
                // これは、code = new bytes(size) を用いて、アセンブリなしで行うこともできます。
                code := mload(0x40)
                // パディングを含む新しい"memory end"です。
                mstore(0x40, add(code, and(add(add(size, 0x20), 0x1f), not(0x1f))))
                // メモリにコードサイズを格納します。
                mstore(code, size)
                // 実際のコードを取得します。これはアセンブリが必要です。
                extcodecopy(addr, add(code, 0x20), 0, size)
            }
        }
    }

.. Inline assembly is also beneficial in cases where the optimizer fails to produce
.. efficient code, for example:

インラインアセンブリは、オプティマイザが効率的なコードを生成できない場合などにも有効です。

.. code-block:: solidity

    // SPDX-License-Identifier: GPL-3.0
    pragma solidity >=0.4.16 <0.10.0;

    library VectorSum {
        // この関数は、現在、オプティマイザが配列アクセスにおける境界チェックを除去しないため、効率が悪くなっています。
        function sumSolidity(uint[] memory data) public pure returns (uint sum) {
            for (uint i = 0; i < data.length; ++i)
                sum += data[i];
        }

        // 列へのアクセスは境界内だけであることが分かっているので、チェックを回避できます。
        // 最初のスロットに配列の長さが入っているので、0x20を配列に追加する必要があります。
        function sumAsm(uint[] memory data) public pure returns (uint sum) {
            for (uint i = 0; i < data.length; ++i) {
                assembly {
                    sum := add(sum, mload(add(add(data, 0x20), mul(i, 0x20))))
                }
            }
        }

        // 上記と同じですが、コード全体をインラインアセンブリで実現します。
        function sumPureAsm(uint[] memory data) public pure returns (uint sum) {
            assembly {
                // 長さ（最初の32バイト）を読み込みます。
                let len := mload(data)

                // 長さのフィールドをスキップします。
                //
                // in-placeでインクリメントできるように一時的な変数を保持します。
                //
                // 注: data をインクリメントすると、このアセンブリブロックの後では data 変数は使用できなくなります。
                let dataElementLocation := add(data, 0x20)

                // 上限に達するまで反復します。
                for
                    { let end := add(dataElementLocation, mul(len, 0x20)) }
                    lt(dataElementLocation, end)
                    { dataElementLocation := add(dataElementLocation, 0x20) }
                {
                    sum := add(sum, mload(dataElementLocation))
                }
            }
        }
    }

.. index:: selector; of a function

外部変数、外部関数、外部ライブラリへのアクセス
----------------------------------------------

Solidityの変数やその他の識別子は、それら名前を使ってアクセスできます。

値型のローカル変数は、インラインアセンブリで直接使用できます。
読み込みと代入の両方が可能です。

メモリを参照するローカル変数は、値そのものではなく、メモリ内の変数のアドレスとして評価されます。
このような変数は代入することもできますが、代入はポインタを変更するだけでデータを変更するわけではないので、Solidityのメモリ管理を尊重する責任があることに注意してください。
:ref:`Solidityの慣習 <conventions-in-solidity>` を参照してください。

.. The variable can also be assigned a new offset, but note that no validation is performed to ensure that the variable will not point beyond ``calldatasize()``.

同様に、静的なサイズのcalldata配列やcalldata構造体を参照するローカル変数は、値そのものではなく、calldata内の変数のアドレスに評価されます。
変数に新しいオフセットを割り当てることもできますが、変数が ``calldatasize()`` を超えてポイントしないことを保証するための検証は行われないことに注意してください。

.. Both values can be assigned to.

外部関数ポインターの場合、アドレスと関数セレクタはそれぞれ ``x.address`` と ``x.selector`` を使ってアクセスできます。
セレクタは右揃えの4バイトで構成されています。
どちらの値も代入可能です。
例えば、以下のようになります。

.. code-block:: solidity
    :force:

    // SPDX-License-Identifier: GPL-3.0
    pragma solidity >=0.8.10 <0.10.0;

    contract C {
        // 返り値を格納する変数 @fun に新しいセレクタとアドレスを代入します。
        function combineToFunctionPointer(address newAddress, uint newSelector) public pure returns (function() external fun) {
            assembly {
                fun.selector := newSelector
                fun.address  := newAddress
            }
        }
    }

.. For dynamic calldata arrays, you can access their calldata offset (in bytes) and length (number of elements) using ``x.offset`` and ``x.length``.
.. Both expressions can also be assigned to, but as for the static case, no validation will be performed to ensure that the resulting data area is within the bounds of ``calldatasize()``.

動的なcalldata配列の場合、 ``x.offset`` と ``x.length`` を使ってcalldataのオフセット（バイト単位）と長さ（要素数）にアクセスできます。
両方の式は代入することもできますが、静的の場合と同様に、結果として得られるデータ領域が ``calldatasize()`` の範囲内にあるかどうかの検証は行われません。

.. For local storage variables or state variables (including transient storage) a single Yul identifier is not sufficient, since they do not necessarily occupy a single full storage slot.
.. Therefore, their "address" is composed of a slot and a byte-offset inside that slot.
.. To retrieve the slot pointed to by the variable ``x``, you use ``x.slot``, and to retrieve the byte-offset you use ``x.offset``.

<<<<<<< HEAD
ローカルストレージ変数や状態変数（transient storage含む）の場合、必ずしも1つのストレージスロットを占有しているわけではないので、単一のYul識別子では不十分です。
そのため、変数の「アドレス」は、スロットとそのスロット内のバイトオフセットで構成されます。
変数 ``x`` が指すスロットを取得するには ``x.slot`` を、バイトオフセットを取得するには ``x.offset`` を使います。
``x`` をそのまま使うとエラーになります。

.. You can also assign to the ``.slot`` part of a local storage variable pointer.
.. For these (structs, arrays or mappings), the ``.offset`` part is always zero.
.. It is not possible to assign to the ``.slot`` or ``.offset`` part of a state variable, though.

また、ローカルストレージの変数ポインタの ``.slot`` 部に代入することもできます。
これら（構造体、配列、マッピング）の場合、 ``.offset`` 部は常にゼロです。
ただし、状態変数の ``.slot`` または ``.offset`` 部分に代入できません。

.. Local Solidity variables are available for assignments, for example:

ローカルSolidityの変数は代入に利用できます。
例:
=======
.. warning::
    The compiler assigns each state variable a disjoint storage region (see
    :ref:`storage layout <storage-inplace-encoding>`). Using ``.slot`` to place two variables in
    overlapping storage lies outside these guarantees, and operations that depend on the layout,
    such as a storage-to-storage copy, may then produce incorrect results.

Local Solidity variables are available for assignments, for example:
>>>>>>> english/develop

.. code-block:: solidity
    :force:

    // SPDX-License-Identifier: GPL-3.0
    pragma solidity >=0.8.28 <0.10.0;

    // This will report a warning
    contract C {
        bool transient a;
        uint b;
        function f(uint x) public returns (uint r) {
            assembly {
                // ストレージスロットのオフセットは無視します。
                // この特別なケースではゼロであることが分かっています。
                r := mul(x, sload(b.slot))
                tstore(a.slot, true)
            }
        }
    }

.. .. warning::

..     If you access variables of a type that spans less than 256 bits
..     (for example ``uint64``, ``address``, or ``bytes16``),
..     you cannot make any assumptions about bits not part of the
..     encoding of the type. Especially, do not assume them to be zero.
..     To be safe, always clear the data properly before you use it
..     in a context where this is important:
..     ``uint32 x = f(); assembly { x := and(x, 0xffffffff) /* now use x */ }``
..     To clean signed types, you can use the ``signextend`` opcode:
..     ``assembly { signextend(<num_bytes_of_x_minus_one>, x) }``

.. warning::

    256ビット未満の型（ ``uint64`` 、 ``address`` 、 ``bytes16`` など）の変数にアクセスする場合、その型のエンコーディングに含まれないビットを仮定することはできません。
    特に、それらをゼロと仮定してはいけません。
    安全のために、このことが重要な文脈で使用する前に、必ずデータを適切にクリアしてください。
    ``uint32 x = f(); assembly { x := and(x, 0xffffffff) /* now use x */ }`` 符号付きの型をクリーンにするには、 ``signextend`` オペコードを使用できます。
    オペコード: ``assembly { signextend(<num_bytes_of_x_minus_one>, x) }``

.. Since Solidity 0.6.0 the name of an inline assembly variable may not
.. shadow any declaration visible in the scope of the inline assembly block
.. (including variable, contract and function declarations).

Solidity 0.6.0以降、インラインアセンブリ変数の名前は、インラインアセンブリブロックのスコープ内で見える宣言（変数宣言、コントラクト宣言、関数宣言を含む）をシャドーイングできません。

.. Since Solidity 0.7.0, variables and functions declared inside the
.. inline assembly block may not contain ``.``, but using ``.`` is
.. valid to access Solidity variables from outside the inline assembly block.
.. However, it is still valid to use dots if you use Solidity in Yul-only mode.

Solidity 0.7.0以降、インラインアセンブリブロック内で宣言された変数や関数は ``.`` を含むことができませんが、インラインアセンブリブロックの外からSolidityの変数にアクセスするために ``.`` を使用することは有効です。
ただし、Solidity を Yul 専用モードで使用している場合は、ドット記法を使っても依然として有効です。

避けるべきこと
--------------

.. Inline assembly might have a quite high-level look, but it actually is extremely
.. low-level. Function calls, loops, ifs and switches are converted by simple
.. rewriting rules and after that, the only thing the assembler does for you is re-arranging
.. functional-style opcodes, counting stack height for
.. variable access and removing stack slots for assembly-local variables when the end
.. of their block is reached.

インラインアセンブリは、かなりハイレベルな見た目をしていますが、実際には極めてローレベルです。
関数呼び出し、ループ、if、スイッチは簡単な書き換えルールで変換され、その後、アセンブラがしてくれるのは、関数型オペコードの再配置、変数アクセスのためのスタックの高さのカウント、ブロックの終わりに達したときのアセンブリローカル変数のスタックスロットの削除だけです。

.. _conventions-in-solidity:

Solidityの慣習
--------------

.. _assembly-typed-variables:

.. Values of Typed Variables

型のある変数の値
================

.. In contrast to EVM assembly, Solidity has types which are narrower than 256 bits,
.. e.g. ``uint24``. For efficiency, most arithmetic operations ignore the fact that
.. types can be shorter than 256
.. bits, and the higher-order bits are cleaned when necessary,
.. i.e., shortly before they are written to memory or before comparisons are performed.
.. This means that if you access such a variable
.. from within inline assembly, you might have to manually clean the higher-order bits
.. first.

EVMアセンブリとは対照的に、Solidityには、 ``uint24`` などの256ビットよりも小さい型があります。
効率化のため、ほとんどの算術演算では、型が256ビットよりも短い可能性があるという事実は無視され、高次のビットは必要に応じて、つまり、メモリに書き込まれる直前や比較が実行される前に、クリーニングされます。
つまり、インラインアセンブリ内でこのような変数にアクセスする場合、最初に高次ビットを手動でクリーニングする必要があるかもしれません。

.. _assembly-memory-management:

メモリー管理
============

.. Solidity manages memory in the following way. There is a "free memory pointer" at position ``0x40`` in memory.
.. If you want to allocate memory, use the memory starting from where this pointer points at and update it.
.. There is no guarantee that the memory has not been used before and thus you cannot assume that its contents are zero bytes.
.. There is no built-in mechanism to release or free allocated memory.
.. Solidity does not guarantee and does not require that the values in memory are placed at positions aligned to a multiple of any value.
.. Here is an assembly snippet you can use for allocating memory that follows the process outlined above

Solidityは次のような方法でメモリを管理しています。
メモリの位置 ``0x40`` に「フリーメモリポインタ」があります。
メモリを確保したい場合は、このポインタが指す位置から始まるメモリを使用し、更新します。
このメモリが以前に使用されていないという保証はないので、その内容が0バイトであると仮定できません。
割り当てられたメモリを解放するメカニズムは組み込まれていません。
Solidity は、メモリ上の値が任意の値の倍数に揃った位置（アラインされた位置）に配置されることを保証も要求もしません。
以下は、上記のプロセスに沿ってメモリを割り当てるために使用できるアセンブリスニペットです。

.. code-block:: yul

    function allocate(length) -> pos {
      pos := mload(0x40)
      mstore(0x40, add(pos, length))
    }

.. The first 64 bytes of memory can be used as "scratch space" for short-term
.. allocation. The 32 bytes after the free memory pointer (i.e., starting at ``0x60``)
.. are meant to be zero permanently and is used as the initial value for
.. empty dynamic memory arrays.
.. This means that the allocatable memory starts at ``0x80``, which is the initial value
.. of the free memory pointer.

メモリの最初の64バイトは、短期的に割り当てられる「スクラッチスペース」として使用できます。
フリーメモリポインタの後の32バイト（つまり ``0x60`` から始まる）は、永久にゼロであることを意味し、空の動的メモリ配列の初期値として使用されます。
つまり、割り当て可能なメモリは、フリーメモリポインタの初期値である ``0x80`` から始まります。

.. Elements in memory arrays in Solidity always occupy multiples of 32 bytes (this is
.. even true for ``bytes1[]``, but not for ``bytes`` and ``string``). Multi-dimensional memory
.. arrays are pointers to memory arrays. The length of a dynamic array is stored at the
.. first slot of the array and followed by the array elements.

Solidityのメモリ配列の要素は、常に32バイトの倍数を占めています（これは ``bytes1[]`` でも当てはまりますが、 ``bytes`` と ``string`` では当てはまりません）。
多次元のメモリ配列は、メモリ配列へのポインタです。
動的配列の長さは、配列の最初のスロットに格納され、その後に配列要素が続きます。

.. .. warning::

..     Statically-sized memory arrays do not have a length field, but it might be added later
..     to allow better convertibility between statically and dynamically-sized arrays; so,
..     do not rely on this.

.. warning::

    静的サイズのメモリ配列にはlengthフィールドがありませんが、静的サイズの配列と動的サイズの配列の間でより良い変換を可能にするために、後に追加されるかもしれませんので、これに頼らないようにしてください。

.. Memory Safety

メモリ安全性
============

.. Without the use of inline assembly, the compiler can rely on memory to remain in a well-defined state at all times.
.. This is especially relevant for :ref:`the new code generation pipeline via Yul IR <ir-breaking-changes>`:
.. this code generation path can move local variables from stack to memory to avoid stack-too-deep errors and perform additional memory optimizations, if it can rely on certain assumptions about memory use.

インラインアセンブリを使用しない場合、コンパイラはメモリが常にwell-definedな状態に保たれることに依存できます。
これは特に :ref:`Yul IRによる新しいコード生成パイプライン <ir-breaking-changes>` に関連しています。
このコード生成パスは、メモリの使用に関する特定の仮定に依存できる場合、スタックからメモリにローカル変数を移動してStack Too Deepを回避し、追加のメモリの最適化を実行できます。

.. While we recommend to always respect Solidity's memory model, inline assembly allows you to use memory in an incompatible way.
.. Therefore, moving stack variables to memory and additional memory optimizations are, by default, globally disabled in the presence of any inline assembly block that contains a memory operation or assigns to Solidity variables in memory.

Solidityのメモリモデルを常に尊重することをお勧めしますが、インラインアセンブリでは互換性のない方法でメモリを使用できます。
したがって、スタック変数をメモリに移動する処理やその他のメモリ最適化は、メモリ操作またはメモリにSolidity変数を割り当てる操作を含むインラインアセンブリブロックの存在下でデフォルトでグローバルに無効になっています。

.. However, you can specifically annotate an assembly block to indicate that it in fact respects Solidity's memory model as follows:

ただし、次のようにアセンブリブロックに特別な注釈を付けて、Solidityのメモリモデルを尊重していることを示すことができます:

.. code-block:: solidity

    assembly ("memory-safe") {
        ...
    }

.. In particular, a memory-safe assembly block may only access the following memory ranges:

特に、メモリセーフなアセンブリブロックは、以下のメモリ範囲にのみアクセスできます:

.. - Memory allocated by Solidity, e.g. memory within the bounds of a memory array you reference.
.. - Temporary memory that is located *after* the value of the free memory pointer at the beginning of the assembly block,
..   i.e. memory that is "allocated" at the free memory pointer without updating the free memory pointer.

- 上記の ``allocate`` 関数のようなメカニズムを使用して自分で割り当てたメモリ。
- Solidityによって割り当てられたメモリ（例: 参照するメモリ配列の境界内のメモリ）。
- 先述したメモリオフセット0と64の間のスクラッチスペース。
- アセンブリブロックの開始時点のフリーメモリポインタの値より *後* に位置する一時的なメモリ。
  すなわち、フリーメモリポインタを更新することなく、フリーメモリポインタに「割り当て」られたメモリ。

.. Furthermore, if the assembly block assigns to Solidity variables in memory, you need to assure that accesses to the Solidity variables only access these memory ranges.

さらに、アセンブリブロックがメモリ上にSolidity変数を割り当てる場合、Solidity変数へのアクセスがこれらのメモリ範囲にのみアクセスすることを保証する必要があります。

.. Since this is mainly about the optimizer, these restrictions still need to be followed, even if the assembly block reverts or terminates.
.. As an example, the following assembly snippet is not memory safe, because the value of ``returndatasize()`` may exceed the 64 byte scratch space:

これは主にオプティマイザに関するものなので、アセンブリブロックがリバートしたり終了したりしても、これらの制限に従う必要があります。
例として、次のアセンブリスニペットはメモリセーフではありません。
なぜなら ``returndatasize()`` の値はスクラッチスペースの範囲である64バイトを超える可能性があるからです:

.. code-block:: solidity

    assembly {
      returndatacopy(0, 0, returndatasize())
      revert(0, returndatasize())
    }

.. On the other hand, the following code *is* memory safe, because memory beyond the location pointed to by the free memory pointer can safely be used as temporary scratch space:

一方、次のコード *は* メモリセーフです。
なぜなら、フリーメモリポインタが指す位置より先のメモリは、一時的なスクラッチスペースとして安全に使用できるからです。

.. code-block:: solidity

    assembly ("memory-safe") {
      let p := mload(0x40)
      returndatacopy(p, 0, returndatasize())
      revert(p, returndatasize())
    }

.. Note that you do not need to update the free memory pointer if there is no following allocation, but you can only use memory starting from the current offset given by the free memory pointer.

次の割り当てがない場合は、フリーメモリポインタを更新する必要はありませんが、フリーメモリポインタが与える現在のオフセットから始まるメモリのみを使用できることに注意してください。

.. If the memory operations use a length of zero, it is also fine to just use any offset (not only if it falls into the scratch space):

メモリ操作で長さ0を使用する場合は、任意のオフセットを使用しても問題ありません（スクラッチスペースに該当する場合のみではありません）:

.. code-block:: solidity

    assembly ("memory-safe") {
      revert(0, 0)
    }

.. Note that not only memory operations in inline assembly itself can be memory-unsafe, but also assignments to Solidity variables of reference type in memory.
.. For example the following is not memory-safe:

インラインアセンブリ自体のメモリ操作だけでなく、メモリ上の参照型のSolidity変数への代入もメモリセーフにならないことがあることに注意してください。
例えば以下のようなものはメモリセーフではありません:

.. code-block:: solidity

    bytes memory x;
    assembly {
      x := 0x40
    }
    x[0x20] = 0x42;

.. Inline assembly that neither involves any operations that access memory nor assigns to any Solidity variables in memory is automatically considered memory-safe and does not need to be annotated.

メモリにアクセスする操作や、メモリ上のSolidity変数への代入を行わないインラインアセンブリは、自動的にメモリセーフとみなされ、アノテーションを付ける必要はありません。

.. warning::
    .. It is your responsibility to make sure that the assembly actually satisfies the memory model.
    .. If you annotate an assembly block as memory-safe, but violate one of the memory assumptions, this **will** lead to incorrect and undefined behavior that cannot easily be discovered by testing.

    アセンブリが実際にメモリモデルを満たしているかどうかを確認するのは、あなたの責任です。
    アセンブリブロックをメモリセーフとアノテーションしても、メモリの前提条件の1つに違反した場合、テストでは容易に発見できない不正確で未定義の動作につながるでしょう。

.. In case you are developing a library that is meant to be compatible across multiple versions of Solidity, you can use a special comment to annotate an assembly block as memory-safe:

Solidityの複数のバージョンで互換性のあるライブラリを開発する場合、特別なコメントを使用してアセンブリブロックをメモリセーフとして注釈できます:

.. code-block:: solidity

    /// @solidity memory-safe-assembly
    assembly {
        ...
    }

<<<<<<< HEAD
.. Note that we will disallow the annotation via comment in a future breaking release; so, if you are not concerned with backward-compatibility with older compiler versions, prefer using the dialect string.

なお、コメントによるアノテーションは、将来のブレーキングリリースで禁止する予定です。
したがって、古いコンパイラのバージョンとの後方互換性にこだわらない場合は、方言文字列を使用することをお勧めします。

.. TODO:
=======
.. warning::
    The ``memory-safe-assembly`` special comment is deprecated and scheduled for removal.
    In new code targeting recent compilers, use the assembly block annotation.
>>>>>>> english/develop

Advanced Safe Use of Memory
---------------------------

Beyond the strict definition of memory-safety given above, there are cases in which you may want to use more than 64 bytes
of scratch space starting at memory offset ``0``. If you are careful, it can be admissible to use memory up to (and not
including) offset ``0x80`` and still safely declare the assembly block as ``memory-safe``.
This is admissible under either of the following conditions:

- By the end of the assembly block, the free memory pointer at offset ``0x40`` is restored to a sane value (i.e. it is either
  restored to its original value or an increment of it due to a manual memory allocation), and the memory word at offset ``0x60``
  is restored to a value of zero.

- The assembly block terminates, i.e. execution can never return to high-level Solidity code. This is the case, for example,
  if your assembly block unconditionally ends in calling the ``revert`` opcode.

Furthermore, you need to be aware that the default-value of dynamic arrays in Solidity point to memory offset ``0x60``, so
for the duration of temporarily changing the value at memory offset ``0x60``, you can no longer rely on getting accurate
length values when reading dynamic arrays, until you restore the zero value at ``0x60``. To be more precise, we only guarantee
safety when overwriting the zero pointer, if the remainder of the assembly snippet does not interact with the memory of
high-level Solidity objects (including by reading from offsets previously stored in variables).
