.. index:: ! value type, ! type;value
.. _value-types:

値型
====

下記で紹介するものは、変数が常に値で渡されるため、値型と呼ばれます。
つまり、関数の引数や代入で使われるときは、常にコピーされます。

:ref:`参照型 <reference-types>` と異なり、値型の宣言ではデータロケーションを指定しません。  
これは、値型がスタック上に格納できるほど小さいためです。
唯一の例外は :ref:`状態変数 <structure-state-variables>` です。  
状態変数はデフォルトでストレージに格納されますが、:ref:`transient <transient-storage>`、:ref:`constant あるいは immutable <constants>` として指定することも可能です。

.. index:: ! bool, ! true, ! false

ブーリアン
----------

``bool``: 可能な値は定数 ``true`` と ``false`` です。

演算子:

* ``!`` （論理的否定）
* ``&&`` （論理積、"and"）
* ``||`` （論理和、"or"）
* ``==`` （等号）
* ``!=`` （不等号）

演算子 ``||`` と ``&&`` は、共通の短絡ルールを適用します。
つまり、式 ``f(x) || g(y)`` において、 ``f(x)`` が ``true`` と評価された場合、 ``g(y)`` はたとえ副作用があったとしても評価されません。

.. index:: ! uint, ! int, ! integer
.. _integers:

整数
----

``int`` / ``uint``: さまざまなサイズの符号付きおよび符号なし整数。
キーワード ``uint8`` ～ ``uint256`` （8～256ビットの符号なし）と ``int8`` ～ ``int256`` を ``8`` の間隔で。
``uint`` と ``int`` は、それぞれ ``uint256`` と ``int256`` のエイリアス。

演算子:

* 比較: ``<=``, ``<``,  ``==``,  ``!=``,  ``>=``, ``>`` ( ``bool`` に評価)
* ビット演算子: ``&``, ``|``, ``^`` (ビットごとの排他的論理和), ``~`` (ビットごとの否定)
* シフト演算子: ``<<`` (左シフト), ``>>`` (右シフト)
* 算術演算子: ``+``, ``-``, 単項 ``-`` (符号付き整数の場合のみ), ``*``, ``/``, ``%`` (モジュロ), ``**`` (指数)

整数型の ``X`` の場合、 ``type(X).min`` と ``type(X).max`` を使って、その型で表現できる最小値と最大値にアクセスできます。

.. warning::

    Solidityの整数は、ある範囲に制限されています。
    例えば、 ``uint32`` の場合、 ``0`` から ``2**32 - 1`` までとなります。
    これらの型に対して算術演算を行うには2つのモードがあります。
    "ラッピング"または"チェックなし"モードと"チェックあり"モードです。
    デフォルトでは、演算は常に"チェック"されます。
    つまり、演算結果が型の値の範囲外になると、呼び出しは :ref:`failing assertion<assert-and-require>` でリバートされます。
    ``unchecked { ... }`` を使って"チェックなし"モードに切り替えることができます。
    詳細は :ref:`unchecked <unchecked>` の項を参照してください。

比較
^^^^

比較の値は、整数値を比較して得られる値です。

ビット演算
^^^^^^^^^^

ビット演算は、数値の2の補数表現に対して行われます。
これは例えば、 ``~int256(0) == int256(-1)`` だということです。

シフト
^^^^^^

シフト演算の結果は、左オペランドの型を持ち、型に合わせて結果を切り捨てます。
右のオペランドは符号なしの型でなければならず、符号ありの型でシフトしようとするとコンパイルエラーになります。

シフトは、以下の方法で2の累乗を使って"シミュレート"できます。
なお、左オペランドの型への切り捨ては常に最後に行われますが、明示的には言及されていません。

-  ``x << y`` は数学的表現で ``x * 2**y`` に相当します。
-  ``x >> y`` は、数学的表現で ``x / 2**y`` を負の無限大に向けて丸めたものに相当します。

.. warning::

    バージョン ``0.5.0`` 以前では、負の ``x`` の右シフト ``x >> y`` は、ゼロに向かって丸められた数学的表現 ``x / 2**y`` に相当していました。
    つまり、右シフトでは、（負の無限大に向かって）切り捨てるのではなく、（ゼロに向かって）切り上げられていたのです。

.. note::

    シフト演算では、算術演算のようなオーバーフローチェックが行われません。
    その代わり、結果は常に切り捨てられます。

加算、減算、乗算
^^^^^^^^^^^^^^^^

加算、減算、乗算には通常のセマンティクスがあり、オーバーフローとアンダーフローに関しては2つの異なるモードがあります。

デフォルトでは、すべての演算はアンダーフローまたはオーバーフローをチェックしますが、 :ref:`unchecked block<unchecked>` を使ってこれを無効にでき、結果としてラッピング演算が行われます。
詳細はこのセクションを参照してください。

``-x`` という表現は、 ``T`` を ``x`` の型として ``(T(0) - x)`` と同等です。
これは、符号付きの型にのみ適用できます。
``x`` が負であれば、 ``-x`` の値は正になります。
また、2の補数表現にはもう1つの注意点があります。

``int x = type(int).min;`` の場合は、 ``-x`` は正の範囲に当てはまりません。
つまり、 ``unchecked { assert(-x == x); }`` は動作し、 ``-x`` という表現をcheckedモードで使用すると、アサーションが失敗するということになります。

除算
^^^^

演算の結果の型は常にオペランドの1つの型であるため、整数の除算は常に整数になります。
Solidityでは、除算はゼロに向かって丸められます。
これは、 ``int256(-5) / int256(2) == int256(-2)`` を意味します。

これに対し、 :ref:`リテラル<rational_literals>` での除算では、任意の精度の分数値が得られることに注意してください。

.. note::

    ゼロによる除算は、 :ref:`パニックエラー<assert-and-require>` を引き起こします。
    このチェックは ``unchecked { ... }`` で無効にできます。

.. note::

    ``type(int).min / (-1)`` という式は、除算でオーバーフローが発生する唯一のケースです。
    チェックされた算術モードでは、これは失敗したアサーションを引き起こしますが、ラッピングモードでは、値は ``type(int).min`` になります。

モジュロ
^^^^^^^^

モジュロ演算 ``a % n`` では、オペランド ``a`` をオペランド ``n`` で除算した後の余り ``r`` が得られますが、ここでは ``q = int(a / n)`` と ``r = a - (n * q)`` が使われています。
つまり、モジュロの結果は左のオペランドと同じ符号（またはゼロ）になり、 ``a % n == -(-a % n)`` は負の ``a`` の場合も同様です。

* ``int256(5) % int256(2) == int256(1)``

* ``int256(5) % int256(-2) == int256(1)``

* ``int256(-5) % int256(2) == int256(-1)``

* ``int256(-5) % int256(-2) == int256(-1)``

.. note::

  ゼロでのモジュロは :ref:`パニックエラー<assert-and-require>` を引き起こします。
  このチェックは ``unchecked { ... }`` で無効にできます。

指数
^^^^

指数計算は、指数が符号なしの型の場合のみ可能です。
指数計算の結果の型は、常に基底の型と同じです。
結果を保持するのに十分な大きさであることに注意し、潜在的なアサーションの失敗やラッピングの動作に備えてください。

.. note::

  チェックされたモードでは、指数計算は小さな基底に対して比較的安価な ``exp`` というオペコードしか使いません。
  ``x**3`` の場合には ``x*x*x`` という表現の方が安いかもしれません。
  いずれにしても、ガスコストのテストとオプティマイザの使用が望まれます。

.. note::

  なお、 ``0**0`` はEVMでは ``1`` と定義されています。

.. index:: ! ufixed, ! fixed, ! fixed point number

固定小数点
----------

.. warning::

    固定小数点数はSolidityではまだ完全にはサポートされていません。
    宣言できますが、代入したり、代入解除したりできません。

``fixed``  /  ``ufixed``: さまざまなサイズの符号付きおよび符号なしの固定小数点数。
キーワード ``ufixedMxN`` と ``fixedMxN`` 、 ``M`` は型で取るビット数、 ``N`` は小数点以下の数を表します。
``M`` は8で割り切れるものでなければならず、8から256ビットまであります。
``N`` は0から80までの値でなければなりません。
``ufixed`` と ``fixed`` は、それぞれ ``ufixed128x18`` と ``fixed128x18`` のエイリアスです。

演算子:

* 比較: ``<=``,  ``<``,  ``==``,  ``!=``,  ``>=``,  ``>`` ( ``bool`` に評価)

* 算術演算子: ``+``,  ``-``, 単項 ``-``,  ``*``,  ``/``,  ``%`` (モジュロ)

.. note::

    浮動小数点（多くの言語では ``float`` と ``double`` 、正確にはIEEE754の数値）と固定小数点の主な違いは、整数部と小数部（小数点以下の部分）に使用するビット数が、前者では柔軟に設定できるのに対し、後者では厳密に定義されていることです。
    一般に、浮動小数点では、ほぼすべての空間を使って数値を表現するが、小数点の位置を決めるのは少数のビットです。

.. index:: address, balance, send, call, delegatecall, staticcall, transfer

.. _address:

アドレス
--------

アドレス型には2つの種類がありますが、ほとんど同じです。

-  ``address``: 20バイトの値（Ethereumのアドレスのサイズ）を保持します。

-  ``address payable``:  ``address`` と同じですが、メンバの ``transfer`` と ``send`` が追加されます。

この区別の背景にある考え方は、 ``address payable`` はEtherを送ることができるアドレスであるのに対し、プレーンな ``address`` はEtherを送ることが想定されない、というものです。
例えば、 ``address`` の変数に格納されたアドレスがEtherを受信できるように構築されていないスマートコントラクトである可能性があります。

型変換:

``address payable`` から ``address`` への暗黙の変換は許されますが、 ``address`` から ``address payable`` への変換は ``payable(<address>)`` を介して明示的に行う必要があります。

``uint160`` 、整数リテラル、 ``bytes20`` 、コントラクト型については、 ``address`` との明示的な変換が可能です。

``address`` 型とコントラクト型の式のみが、明示的な変換 ``payable(...)`` によって ``address payable`` 型に変換できます。
コントラクト型については、コントラクトがEtherを受信できる場合、つまりコントラクトが :ref:`receive <receive-ether-function>` またはpayableのフォールバック関数を持っている場合にのみ、この変換が可能です。
``payable(0)`` は有効であり、このルールの例外であることに注意してください。

.. note::

    .. Also starting from that version, contracts are not implicitly convertible to the ``address`` type, but can still be explicitly converted to ``address`` or to ``address payable``, if they have a receive or payable fallback function.

    ``address`` 型の変数が必要で、その変数にEtherを送ろうと思っているなら、その変数の型を ``address payable`` と宣言して、この要求を見えるようにします。
    また、この区別や変換はできるだけ早い段階で行うようにしてください。
    ``address``と ``address payable``の区別はバージョン0.5.0で導入されました。
    また、そのバージョンからコントラクトは暗黙的に ``address`` 型に変換できませんが、receiveまたはpayable fallback関数があれば、明示的に ``address`` または ``address payable`` 型に変換できます。

演算子:

* ``<=``, ``<``, ``==``,  ``!=``, ``>=``, ``>``

.. warning::

    より大きなバイトサイズを使用する型、例えば ``bytes32`` などを ``address`` に変換した場合、 ``address`` は切り捨てられます。
    変換の曖昧さを減らすために、バージョン0.4.24以降のコンパイラでは、変換時に切り捨てを明示することを強制するようになっています。
    例えば、32バイトの値 ``0x111122223333444455556666777788889999AAAABBBBCCCCDDDDEEEEFFFFCCCC`` を考えてみましょう。

    ``address(bytes20(b))`` を使うと ``0x111122223333444455556666777788889999aAaa`` になり、 ``address(uint160(uint256(b)))`` を使うと ``0x777788889999AaAAbBbbCcccddDdeeeEfFFfCcCc`` になります。

.. note::

    .. Mixed-case hexadecimal numbers conforming to `EIP-55 <https://github.com/ethereum/EIPs/blob/master/EIPS/eip-55.md>`_ are automatically treated as literals of the ``address`` type.

    `EIP-55 <https://github.com/ethereum/EIPs/blob/master/EIPS/eip-55.md>`_ に準拠した大文字小文字混在の16進数は自動的に ``address`` 型のリテラルとして扱われます。
    :ref:`アドレスリテラル <address_literals>` を参照してください。

.. _members-of-addresses:

アドレスのメンバ
^^^^^^^^^^^^^^^^

全メンバーのアドレスの早見表は、 :ref:`address_related` を参照してください。

<<<<<<< HEAD
* ``balance`` と ``transfer``

プロパティ ``balance`` を使ってアドレスの残高を照会したり、 ``transfer`` 関数を使って支払先のアドレスにイーサ（wei単位）を送信したりすることが可能です。
=======
.. _balance-transfer-address-members:

* ``balance`` and ``transfer``

    It is possible to query the balance of an address using the property ``balance``
    and to send Ether (in units of wei) to a payable address using the ``transfer`` function:
>>>>>>> english/develop

    .. code-block:: solidity
        :force:

        address payable x = payable(0x123);
        address myAddress = address(this);
        if (x.balance < 10 && myAddress.balance >= 10) x.transfer(10);

<<<<<<< HEAD
``transfer`` 関数は、現在のコントラクトの残高が十分でない場合や、Ether送金が受信アカウントで拒否された場合に失敗します。
``transfer`` 関数は失敗するとリバートします。

.. note::

    ``x`` がコントラクトアドレスの場合、そのコード（具体的には、 :ref:`receive-ether-function` があればその :ref:`receive-ether-function` 、 :ref:`fallback-function` があればその :ref:`fallback-function` ）が ``transfer`` コールとともに実行されます（これはEVMの機能であり、防ぐことはできません）。
    その実行がガス欠になるか、何らかの形で失敗した場合、Ether送金はリバートされ、現在のコントラクトは例外的に停止します。

* ``send``

``send`` は、 ``transfer`` の低レベルのカウンターパートです。
実行に失敗した場合、現在のコントラクトは例外的に停止しませんが、 ``send`` は ``false`` を返します。

.. warning::
=======
    The ``transfer`` function fails if the balance of the current contract is not large enough
    or if the Ether transfer is rejected by the receiving account. The ``transfer`` function
    reverts on failure.

    .. note::
        If ``x`` is a contract address, its code (more specifically: its :ref:`receive-ether-function`, if present, or otherwise its :ref:`fallback-function`, if present) will be executed together with the ``transfer`` call (this is a feature of the EVM and cannot be prevented). If that execution runs out of gas or fails in any way, the Ether transfer will be reverted and the current contract will stop with an exception.

    .. warning::
        ``transfer`` is deprecated and scheduled for removal.
        Simple ether transfers can still be performed using the :ref:`call function <address_call_functions>`
        with with an optionally provided maximum amount of gas and empty payload, i.e., ``call{value: <amount>}("")``.
        By default this forwards all the remaining gas, subject to additional limits imposed by some EVM versions
        (such as the `63/64th rule <https://eips.ethereum.org/EIPS/eip-150>`_ introduced by ``tangerineWhistle``).
        As with any external call, the ``gas`` call option can be used to set a lower limit.

        While it is possible to recreate the functionality by explicitly setting the limit to the value of the stipend (2300 gas),
        this value no longer holds its original meaning due to changing opcode costs.
        It is recommended to use different means to protect against reentrancy.

.. _send-address-member:

* ``send``

    ``send`` is the low-level counterpart of ``transfer``. If the execution fails, the current contract will not stop with an exception, but ``send`` will return ``false``.

    .. warning::
        There are some dangers in using ``send``: The transfer fails if the call stack depth is at 1024
        (this can always be forced by the caller) and it also fails if the recipient runs out of gas. So in order
        to make safe Ether transfers, always check the return value of ``send``, use ``transfer`` or even better:
        use a pattern where the recipient withdraws the Ether.

    .. warning::
        ``send`` is deprecated and scheduled for removal.
        Simple ether transfers can still be performed using the :ref:`call function <address_call_functions>`
        with with an optionally provided maximum amount of gas and empty payload, i.e., ``call{value: <amount>}("")``.
        By default this forwards all the remaining gas, subject to additional limits imposed by some EVM versions
        (such as the `63/64th rule <https://eips.ethereum.org/EIPS/eip-150>`_ introduced by ``tangerineWhistle``).
        As with any external call, the ``gas`` call option can be used to set a lower limit.

        While it is possible to recreate the functionality by explicitly setting the limit to the value of the stipend (2300 gas),
        this value no longer holds its original meaning due to changing opcode costs.
        It is recommended to use different means to protect against reentrancy.

.. _address_call_functions:
>>>>>>> english/develop

    ``send`` の使用にはいくつかの危険性があります。
    コールスタックの深さが1024の場合（これは常に呼び出し側で強制できます）、送金は失敗し、また、受信者がガス欠になった場合も失敗します。
    したがって、安全なEther送金を行うためには、 ``send`` の戻り値を常にチェックするか、 ``transfer`` を使用するか、あるいはさらに良い方法として、受信者がEtherを引き出すパターンを使用してください。

<<<<<<< HEAD
* ``call``, ``delegatecall``, ``staticcall``

ABIに準拠していないコントラクトとのインターフェースや、エンコーディングをより直接的に制御するために、関数 ``call`` 、 ``delegatecall`` 、 ``staticcall`` が用意されています。
これらの関数はすべて1つの ``bytes memory`` パラメータを受け取り、成功条件（ ``bool`` ）と戻りデータ（ ``bytes memory`` ）を返します。
関数 ``abi.encode``、 ``abi.encodePacked``、 ``abi.encodeWithSelector``、 ``abi.encodeWithSignature`` は、構造化データのエンコードに使用できます。

例:
=======
    In order to interface with contracts that do not adhere to the ABI,
    or to get more direct control over the encoding,
    the functions ``call``, ``delegatecall`` and ``staticcall`` are provided.
    They all take a single ``bytes memory`` parameter and
    return the success condition (as a ``bool``) and the returned data
    (``bytes memory``).
    The functions ``abi.encode``, ``abi.encodePacked``, ``abi.encodeWithSelector``
    and ``abi.encodeWithSignature`` can be used to encode structured data.

    Example:
>>>>>>> english/develop

    .. code-block:: solidity

        bytes memory payload = abi.encodeWithSignature("register(string)", "MyName");
        (bool success, bytes memory returnData) = address(nameReg).call(payload);
        require(success);

<<<<<<< HEAD
.. warning::

    これらの関数はすべて低レベルの関数であり、注意して使用する必要があります。
    特に、未知のコントラクトは悪意を持っている可能性があり、それを呼び出すと、そのコントラクトに制御を渡すことになり、そのコントラクトが自分のコントラクトにコールバックする可能性があるので、コールが戻ってきたときの自分の状態変数の変化に備えてください。
    他のコントラクトとやりとりする通常の方法は、コントラクトオブジェクト（ ``x.f()`` ）の関数を呼び出すことです。

.. note::

    以前のバージョンのSolidityでは、これらの関数が任意の引数を受け取ることができ、また、 ``bytes4`` 型の第1引数の扱いが異なっていました。
    これらのエッジケースはバージョン0.5.0で削除されました。

``gas`` モディファイアで供給ガスを調整することが可能です。
=======
    .. warning::
        All these functions are low-level functions and should be used with care.
        Specifically, any unknown contract might be malicious and if you call it, you
        hand over control to that contract which could in turn call back into
        your contract, so be prepared for changes to your state variables
        when the call returns. The regular way to interact with other contracts
        is to call a function on a contract object (``x.f()``).

    .. note::
        Previous versions of Solidity allowed these functions to receive
        arbitrary arguments and would also handle a first argument of type
        ``bytes4`` differently. These edge cases were removed in version 0.5.0.

    It is possible to adjust the supplied gas with the ``gas`` modifier:
>>>>>>> english/develop

    .. code-block:: solidity

        address(nameReg).call{gas: 1000000}(abi.encodeWithSignature("register(string)", "MyName"));

<<<<<<< HEAD
同様に、送金するEtherの値も制御できます。
=======
    Similarly, the supplied Ether value can be controlled too:
>>>>>>> english/develop

    .. code-block:: solidity

        address(nameReg).call{value: 1 ether}(abi.encodeWithSignature("register(string)", "MyName"));

<<<<<<< HEAD
最後に、これらのモディファイアは組み合わせることができます。
その順番は問題ではありません。
=======
    Lastly, these modifiers can be combined. Their order does not matter:
>>>>>>> english/develop

    .. code-block:: solidity

        address(nameReg).call{gas: 1000000, value: 1 ether}(abi.encodeWithSignature("register(string)", "MyName"));

<<<<<<< HEAD
同様の方法で、関数 ``delegatecall`` を使用できます。
違いは、与えられたアドレスのコードのみが使用され、他のすべての側面（ストレージ、残高、...）は、現在のコントラクトから取得されます。
``delegatecall`` の目的は、別のコントラクトに保存されているライブラリコードを使用することです。
ユーザーは、両方のコントラクトのストレージのレイアウトが、delegatecallを使用するのに適していることを確認しなければなりません。

.. note::

    Homestead以前のバージョンでは、 ``callcode`` という限定されたバリアントのみが利用可能で、オリジナルの ``msg.sender`` と ``msg.value`` の値にアクセスできませんでした。
    この関数はバージョン0.5.0で削除されました。

Byzantiumから ``staticcall`` も使えるようになりました。
これは基本的に ``call`` と同じですが、呼び出された関数が何らかの形で状態を変更するとリバートされます。

``call``、 ``delegatecall``、 ``staticcall`` の3つの関数は、非常に低レベルな関数で、Solidityの型安全性を壊してしまうため、 *最後の手段* としてのみ使用してください。

``gas`` オプションは3つの方式すべてで利用できますが、 ``value`` オプションは ``call`` でのみ利用できます。

.. note::
=======
    In a similar way, the function ``delegatecall`` can be used: the difference is that only the code of the given address is used, all other aspects (storage, balance, ...) are taken from the current contract. The purpose of ``delegatecall`` is to use library code which is stored in another contract. The user has to ensure that the layout of storage in both contracts is suitable for delegatecall to be used.

    The function ``staticcall`` can be used as well. This is basically the same as ``call``, but will revert if the called function modifies the state in any way.

    All three functions ``call``, ``delegatecall`` and ``staticcall`` are very low-level functions and should only be used as a *last resort* as they break the type-safety of Solidity.

    The ``gas`` option is available on all three methods, while the ``value`` option is only available
    on ``call``.

    .. note::
        It is best to avoid relying on hardcoded gas values in your smart contract code,
        regardless of whether state is read from or written to, as this can have many pitfalls.
        Also, access to gas might change in the future.
>>>>>>> english/develop

    スマートコントラクトのコードでは、状態の読み書きにかかわらず、ハードコードされたガスの値に依存することは、多くの落とし穴があるので避けたほうがよいでしょう。
    また、ガスへのアクセスが将来変わる可能性もあります。

<<<<<<< HEAD
* ``code`` と ``codehash``

.. You can query the deployed code for any smart contract.
.. Use ``.code`` to get the EVM bytecode as a ``bytes memory``, which might be empty.
.. Use ``.codehash`` to get the Keccak-256 hash of that code (as a ``bytes32``).
.. Note that ``addr.codehash`` is cheaper than using ``keccak256(addr.code)``.

スマートコントラクトのデプロイコードをクエリできます。
``.code`` を使用すると、EVMバイトコードを ``bytes memory`` として取得できます。
そのコードのkeccak-256ハッシュを取得するには ``.codehash`` を使用します（ ``bytes32`` として）。
なお、 ``addr.codehash`` は ``keccak256(addr.code)`` を使用するよりもコストが小さいです。

.. warning::
    .. The output of ``addr.codehash`` may be ``0`` if the account associated with ``addr`` is empty or non-existent
    .. (i.e., it has no code, zero balance, and zero nonce as defined by `EIP-161 <https://eips.ethereum.org/EIPS/eip-161>`_).
    .. If the account has no code but a non-zero balance or nonce, then ``addr.codehash`` will output the Keccak-256 hash of empty data
    .. (i.e., ``keccak256("")`` which is equal to ``c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470``), as defined by `EIP-1052 <https://eips.ethereum.org/EIPS/eip-1052>`_.

    ``addr.codehash`` の出力は、``addr`` に関連付けられたアカウントが空または存在しない場合  
    （すなわち、コードがなく、残高がゼロで、nonce もゼロである状態。これは `EIP-161 <https://eips.ethereum.org/EIPS/eip-161>`_ で定義されています）、  
    ``0`` になることがあります。

    アカウントにコードは存在しないが、残高または nonce がゼロでない場合、  
    ``addr.codehash`` は空データに対する Keccak-256 ハッシュ（すなわち ``keccak256("")``）を返します。  
    これは `EIP-1052 <https://eips.ethereum.org/EIPS/eip-1052>`_ で定義されており、  
    その値は ``c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470`` です。

.. note::

    すべてのコントラクトは ``address`` 型に変換できるので、 ``address(this).balance`` を使って現在のコントラクトの残高を照会することが可能です。
=======
    You can query the deployed code for any smart contract. Use ``.code`` to get the EVM bytecode as a
    ``bytes memory``, which might be empty. Use ``.codehash`` to get the Keccak-256 hash of that code
    (as a ``bytes32``). Note that ``addr.codehash`` is cheaper than using ``keccak256(addr.code)``.

    .. warning::
        The output of ``addr.codehash`` may be ``0`` if the account associated with ``addr`` is empty or non-existent
        (i.e., it has no code, zero balance, and zero nonce as defined by `EIP-161 <https://eips.ethereum.org/EIPS/eip-161>`_).
        If the account has no code but a non-zero balance or nonce, then ``addr.codehash`` will output the Keccak-256 hash of empty data
        (i.e., ``keccak256("")`` which is equal to ``c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470``), as defined by
        `EIP-1052 <https://eips.ethereum.org/EIPS/eip-1052>`_.

    .. note::
        All contracts can be converted to ``address`` type, so it is possible to query the balance of the
        current contract using ``address(this).balance``.
>>>>>>> english/develop

.. index:: ! contract type, ! type; contract

.. _contract_types:

コントラクト型
--------------

すべての :ref:`コントラクト<contracts>` はそれ自身の型を定義します。
コントラクトを、それらが継承するコントラクトに暗黙的に変換できます。
コントラクトは、 ``address`` 型との間で明示的に変換できます。

``address payable`` 型との間の明示的な変換は、コントラクト型にreceiveまたはpayableのフォールバック関数がある場合にのみ可能です。
変換は ``address(x)`` を使用して行われます。
コントラクト型にreceiveまたはpayment fallback関数がない場合、 ``address payable`` への変換は ``payable(address(x))`` を使用して行うことができます。
詳細は、:ref:`アドレス型<address>` の項を参照してください。

.. note::

    バージョン0.5.0以前は、コントラクトはアドレス型から直接派生し、 ``address`` と ``address payable`` の区別はありませんでした。

コントラクト型（ ``MyContract c`` ）のローカル変数を宣言すると、そのコントラクトで関数を呼び出すことができます。
ただし、同じコントラクト型のどこかから代入するように注意してください。

また、コントラクトをインスタンス化することもできます（新規に作成することを意味します）。
詳細は :ref:`'Contracts via new'<creating-contracts>` の項を参照してください。

コントラクトのデータ表現は ``address`` 型と同じで、この型は :ref:`ABI<ABI>` でも使用されています。

コントラクトは、いかなる演算子もサポートしません。

コントラクト型のメンバは、 ``public`` とマークされた状態変数を含むコントラクトの外部関数です。

コントラクト ``C`` の場合は、 ``type(C)`` を使ってコントラクトに関する :ref:`型情報<meta-type>` にアクセスできます。

.. index:: byte array, bytes32

固定長バイト列
--------------

``bytes1`` ,  ``bytes2`` ,  ``bytes3`` , ...,  ``bytes32`` の値は、1から最大32までのバイト列を保持します。

演算子:

* 比較: ``<=``,  ``<``,  ``==``,  ``!=``,  ``>=``,  ``>``  ( ``bool`` に評価)

* ビット演算子: ``&``, ``|``, ``^`` （ビットごとの排他的論理和）, ``~`` （ビットごとの否定）

* シフト演算子: ``<<`` (左シフト), ``>>`` (右シフト)

* インデックスアクセス: ``x`` が型 ``bytesI`` の場合、 ``0 <= k < I`` において ``x[k]``  は ``k`` 番目のバイトを返します（読み取り専用）。

シフト演算子は、右オペランドに符号なし整数型を指定して動作します（ただし、左オペランドの型を返します）が、この型はシフトするビット数を表します。
符号付きの型でシフトするとコンパイルエラーになります。

メンバー:

* ``.length`` は、バイト列の固定長を出力します（読み取り専用）。

.. note::

    ``bytes1[]`` 型はバイトの配列ですが、パディングのルールにより、各要素ごとに31バイトのスペースを無駄にしています（ストレージを除く）。
    代わりに ``bytes`` 型を使うのが良いでしょう。

.. note::
    
    .. Prior to version 0.8.0, ``byte`` used to be an alias for ``bytes1``.

    バージョン 0.8.0 より前では、 ``byte`` は ``bytes1`` のエイリアスとして使用されていました。

.. index:: address, ! literal;address

.. _address_literals:

アドレスリテラル
----------------

アドレスチェックサムテストに合格した16進数リテラル（例:  ``0xdCad3a6d3569DF655070DEd06cb7A1b2Ccd1D3AF`` ）は ``address`` 型です。
16進数リテラルの長さが39桁から41桁の間で、チェックサムテストに合格しない場合はエラーになります。
エラーを取り除くには、ゼロを前置（整数型の場合）または後置（bytesNN型の場合）する必要があります。

.. note::

    混合ケースのアドレスチェックサムフォーマットは `EIP-55 <https://github.com/ethereum/EIPs/blob/master/EIPS/eip-55.md>`_ で定義されています。

.. index:: integer, rational number, ! literal;rational

.. _rational_literals:

有理数リテラルと整数リテラル
----------------------------

整数リテラルは、0～9の範囲の数字の列で構成されます。
小数点以下の数字として解釈されます。
例えば、 ``69`` は69を意味します。
Solidityには8進数のリテラルは存在せず、先頭のゼロは無効です。

.. Decimal fractional literals are formed by a ``.`` with at least one number after the decimal point.
.. Examples include ``.1`` and ``1.3`` (but not ``1.``).

10進数の小数リテラルは小数点 ``.`` の後に少なくとも1つの数字で形成されます。
例としては ``.1`` や ``1.3`` があります（ただし ``1.`` は含まれません）。

``2e10`` のような科学的表記（指数表記）もサポートされています。
仮数は小数でも構いませんが、指数は整数でなければなりません。
``MeE`` というリテラルは ``M * 10**E`` と同じ意味です。
例としては、 ``2e10`` 、 ``-2e10`` 、 ``2e-10`` 、 ``2.5e1`` などがあります。

アンダースコアは、読みやすくするために数値リテラルの桁を区切るのに使用できます。
例えば、10進法の ``123_000`` 、16進法の ``0x2eff_abde`` 、科学的10進法の ``1_2e345_678`` はすべて有効です。
アンダースコアは2つの数字の間にのみ使用でき、連続したアンダースコアは1つしか使用できません。
アンダースコアを含む数値リテラルには、追加の意味はなく、アンダースコアは無視されます。

.. Number literal expressions retain arbitrary precision until they are converted to a non-literal type (i.e. by using them together with anything other than a number literal expression (like boolean literals) or by explicit conversion).

数値リテラル式は、非リテラル型に変換されるまで（すなわち、数値リテラル式以外のもの（ブーリアンリテラルなど）と一緒に使用するか、明示的に変換することにより）、任意の精度を保持します。
このため、数値リテラル式では、計算がオーバーフローしたり、除算が切り捨てられたりすることはありません。

例えば、 ``(2**800 + 1) - 2**800`` の結果は定数 ``1`` （ ``uint8`` 型）になりますが、中間の結果はマシンのワードサイズに収まりません。
さらに、 ``.5 * 8`` の結果は整数の ``4`` になります（ただし、その間には非整数が使われています）。

.. warning::
    .. While most operators produce a literal expression when applied to literals, there are certain operators that do not follow this pattern:

    ほとんどの演算子はリテラルに適用するとリテラル式を生成するが、このパターンに従わない演算子もあります:

    - 三項演算子（ ``... ? ... : ...`` ）
    - 配列の添字（ ``<array>[<index>]`` ）

    .. You might expect expressions like ``255 + (true ? 1 : 0)`` or ``255 + [1, 2, 3][0]`` to be equivalent to using the literal 256 directly, but in fact they are computed within the type ``uint8`` and can overflow.

    ``255 + (true ? 1 : 0)`` や ``255 + [1, 2, 3][0]`` のような式は、256というリテラルを直接使うのと同じだと思うかもしれませんが、実際には ``uint8`` 型の中で計算されるためオーバーフローする可能性があります。

整数に適用できる演算子は、オペランドが整数であれば、数リテラル式にも適用できます。
2つのうちいずれかが小数の場合、ビット演算は許可されず、指数が小数の場合、指数演算は許可されません（非有理数になってしまう可能性があるため）。

リテラル数を左（またはベース）オペランドとし、整数型を右（指数）オペランドとするシフトと指数計算は、右（指数）オペランドの型にかかわらず、常に ``uint256`` （非負のリテラルの場合）または ``int256`` （負のリテラルの場合）型で実行されます。

.. warning::

    バージョン0.4.0以前のSolidityでは、整数リテラルの除算は切り捨てられていましたが、有理数に変換されるようになりました。
    つまり、 ``5 / 2`` は ``2`` とはならず、 ``2.5`` となります。

.. note::

    Solidityでは、有理数ごとに数リテラル型が用意されています。
    整数リテラルと有理数リテラルは、数リテラル型に属します。
    また、すべての数リテラル式（数リテラルと演算子のみを含む式）は、数リテラル型に属します。
    つまり、数リテラル式 ``1 + 2`` と ``2 + 1`` は、有理数3に対して同じ数リテラル型に属しています。

.. note::

    数リテラル式は、非リテラル式と一緒に使われると同時に、非リテラル型に変換されます。
    型に関係なく、以下の ``b`` に割り当てられた式の値は整数と評価されます。
    ``a`` は ``uint128`` 型なので、 ``2.5 + a`` という式は適切な型を持っていなければなりませんが。
    ``2.5`` と ``uint128`` の型には共通の型がないので、Solidityのコンパイラはこのコードを受け入れません。

.. code-block:: solidity

    uint128 a = 1;
    uint128 b = 2.5 + a + 0.5;

.. index:: ! literal;string, string
.. _string_literals:

文字列リテラルと文字列型
------------------------

文字列リテラルは、ダブルクオートまたはシングルクオート（ ``"foo"`` または ``'bar'`` ）で記述され、連続した複数の部分に分割することもできます（ ``"foo" "bar"`` は ``"foobar"`` に相当）。
これは長い文字列を扱う際に便利です。
また、C言語のように末尾にゼロを付けることはなく、 ``"foo"`` は4バイトではなく3バイトです。
整数リテラルと同様に、その型は様々ですが、 ``bytes1``, ..., ``bytes32`` に暗黙のうちに変換され、それが適合する場合は、 ``bytes`` や ``string`` に変換されます。

例えば、 ``bytes32 samevar = "stringliteral"`` では文字列リテラルが ``bytes32`` 型に割り当てられると、生のバイト形式で解釈されます。

文字列リテラルには、印刷可能なASCII文字のみを含めることができます。
つまり、0x20から0x7Eまでの文字です。

さらに、文字列リテラルは以下のエスケープ文字にも対応しています。

- ``\<newline>`` (実際の改行のエスケープ)
- ``\\`` (バックスラッシュ)
- ``\'`` (シングルクォート)
- ``\"`` (ダブルクォート)
- ``\n`` (改行)
- ``\r`` (キャリッジリターン)
- ``\t`` (タブ)
- ``\xNN`` (ヘックスエスケープ、下記参照)
- ``\uNNNN`` (Unicodeエスケープ、下記参照)

``\xNN`` は16進数の値を受け取り、適切なバイトを挿入します。
``\uNNNN`` はUnicodeコードポイントを受け取り、UTF-8シーケンスを挿入します。

.. note::

    バージョン0.8.0までは、さらに3つのエスケープシーケンスがありました。
    ``\b``、 ``\f``、 ``\v`` です。
    これらは他の言語ではよく使われていますが、実際にはほとんど必要ありません。
    もし必要であれば、他のASCII文字と同じように16進数のエスケープ、すなわち ``\x08`` 、 ``\x0c`` 、 ``\x0b`` を使って挿入できます。

次の例の文字列の長さは10バイトです。
この文字列は、改行バイトで始まり、ダブルクォート、シングルクォート、バックスラッシュ文字、そして（セパレータなしで）文字列 ``abcdef`` が続きます。

.. code-block:: solidity
    :force:

    "\n\"\'\\abc\
    def"

改行ではないUnicodeの行終端記号（LF、VF、FF、CR、NEL、LS、PSなど）は、文字列リテラルを終了するものとみなされます。
改行が文字列リテラルを終了させるのは、その前に ``\`` がない場合のみです。

.. index:: ! literal;unicode

Unicodeリテラル
---------------

通常の文字列リテラルはASCIIのみを含むことができますが、Unicodeリテラル（キーワード ``unicode`` を前に付けたもの）は、有効なUTF-8シーケンスを含むことができます。
また、Unicodeリテラルは、通常の文字列リテラルと同じエスケープシーケンスにも対応しています。

.. code-block:: solidity

    string memory a = unicode"Hello 😃";

.. index:: ! literal;hexadecimal, bytes

16進数リテラル
--------------

16進数リテラルは、キーワード ``hex`` を前に付け、ダブルクオートまたはシングルクオートで囲みます（ ``hex"001122FF"`` 、 ``hex'0011_22_FF'`` ）。
リテラルの内容は16進数でなければならず、バイト境界のセパレータとしてアンダースコアを1つ使用することも可能です。
リテラルの値は、16進数をバイナリ表現したものになります。

空白で区切られた複数の16進数リテラルは、1つのリテラルに連結されます。
``hex"00112233" hex"44556677"`` は ``hex"0011223344556677"`` と同じです。

16進数リテラルはある意味では、 :ref:`文字列リテラル <string_literals>` のように振る舞いますが、暗黙的に ``string`` 型に変換されるわけではありません。

.. index:: enum

.. _enums:

列挙
----

<<<<<<< HEAD
列挙（enum）はSolidityでユーザー定義型を作成する一つの方法です。
すべての整数型との間で明示的に変換できますが、暗黙的な変換はできません。
整数型からの明示的な変換は、実行時に値が列挙型の範囲内にあるかどうかをチェックし、そうでない場合は :ref:`パニックエラー<assert-and-require>` を発生させます。
列挙型は少なくとも1つのメンバーを必要とし、宣言時のデフォルト値は最初のメンバーです。
列挙型は256以上のメンバーを持つことはできません。
=======
Enums are one way to create a user-defined type in Solidity. They are explicitly convertible
to and from all unsigned integer types but implicit conversion is not allowed. The explicit conversion
from integer checks at runtime that the value lies inside the range of the enum and causes a
:ref:`Panic error<assert-and-require>` otherwise.
Enums require at least one member, and its default value when declared is the first member.
Enums cannot have more than 256 members.
>>>>>>> english/develop

データ表現は、C言語のenumと同じです。
オプションは、 ``0`` から始まる後続の符号なし整数値で表されます。

``type(NameOfEnum).min`` と ``type(NameOfEnum).max`` を使えば、与えられたenumの最小値と最大値を得ることができます。

.. code-block:: solidity

    // SPDX-License-Identifier: GPL-3.0
    pragma solidity >=0.8.8 <0.10.0;

    contract test {
        enum ActionChoices { GoLeft, GoRight, GoStraight, SitStill }
        ActionChoices choice;
        ActionChoices constant defaultChoice = ActionChoices.GoStraight;

        function setGoStraight() public {
            choice = ActionChoices.GoStraight;
        }

        // 列挙型はABIの一部ではないため、Solidityの外部に対して、「getChoice」の署名は自動的に「getChoice() returns (uint8)」に変更されることになります。
        function getChoice() public view returns (ActionChoices) {
            return choice;
        }

        function getDefaultChoice() public pure returns (uint) {
            return uint(defaultChoice);
        }

        function getLargestValue() public pure returns (ActionChoices) {
            return type(ActionChoices).max;
        }

        function getSmallestValue() public pure returns (ActionChoices) {
            return type(ActionChoices).min;
        }
    }

.. note::

    Enumは、コントラクトやライブラリの定義とは別に、ファイルレベルで宣言することもできます。

.. index:: ! user defined value type, custom type

.. _user-defined-value-types:

ユーザー定義の値型
------------------

ユーザー定義の値型は、基本的な値型をゼロコストで抽象化して作成できます。
これは、エイリアスに似ていますが、型の要件がより厳しくなっています。

ユーザー定義の値型は、 ``type C is V`` を使って定義されます。
``C`` は新しく導入される型の名前で、 ``V`` は組み込みの値の型（「基礎となる型」）でなければなりません。
関数 ``C.wrap`` は、基礎となる型からカスタム型への変換に使用されます。
同様に、関数 ``C.unwrap`` はカスタム型から基礎型への変換に使用されます。

``C`` 型には、演算子や付属のメンバ関数がありません。
特に、演算子 ``==`` も定義されていません。
他の型との間の明示的および暗黙的な変換は許されません。

このような型の値のデータ表現は、基礎となる型から継承され、基礎となる型はABIでも使用されます。

次の例では、18桁の10進数固定小数点型を表すカスタム型 ``UFixed256x18`` と、その型に対して算術演算を行うための最小限のライブラリを示しています。

.. code-block:: solidity

    // SPDX-License-Identifier: GPL-3.0
    pragma solidity >=0.8.8 <0.10.0;

    // 18進数、256ビット幅の固定小数点型をユーザー定義の値型を使用して表現します。
    type UFixed256x18 is uint256;

    /// UFixed256x18に対して固定小数点演算を行うための最小限のライブラリ
    library FixedMath {
        uint constant multiplier = 10**18;

        /// 2つのUFixed256x18の値を足します。
        /// uint256のチェックされた算術に依存して、オーバーフローでリバートします。
        function add(UFixed256x18 a, UFixed256x18 b) internal pure returns (UFixed256x18) {
            return UFixed256x18.wrap(UFixed256x18.unwrap(a) + UFixed256x18.unwrap(b));
        }
        /// UFixed256x18の値とuint256の値を掛けます。
        /// uint256のチェックされた算術に依存して、オーバーフローでリバートします。
        function mul(UFixed256x18 a, uint256 b) internal pure returns (UFixed256x18) {
            return UFixed256x18.wrap(UFixed256x18.unwrap(a) * b);
        }
        /// UFixed256x18の数のフロアを取ります。
        /// @return `a` を超えない最大の整数。
        function floor(UFixed256x18 a) internal pure returns (uint256) {
            return UFixed256x18.unwrap(a) / multiplier;
        }
        /// uint256 を同じ値の UFixed256x18 に変換します。
        /// 整数が大きすぎる場合はリバートします。
        function toUFixed256x18(uint256 a) internal pure returns (UFixed256x18) {
            return UFixed256x18.wrap(a * multiplier);
        }
    }

``UFixed256x18.wrap`` と ``FixedMath.toUFixed256x18`` は同じ署名を持っていますが、全く異なる2つの処理を行っていることに注目してください。
``UFixed256x18.wrap`` 関数は入力と同じデータ表現の ``UFixed256x18`` を返すのに対し、 ``toUFixed256x18`` は同じ数値を持つ ``UFixed256x18`` を返します。

.. index:: ! function type, ! type; function

.. _function_types:

関数型
------

関数型は、関数の型です。
関数型の変数は、関数から代入でき、関数型のパラメータは、関数呼び出しに関数を渡したり、関数呼び出しから関数を返したりするのに使われます。
関数型には、 *内部（internal）* 関数と *外部（external）* 関数の2種類があります。

内部関数は、現在のコントラクトのコンテキストの外では実行できないため、現在のコントラクトの内部（より具体的には、現在のコードユニットの内部で、内部ライブラリ関数や継承された関数も含む）でのみ呼び出すことができます。
内部関数の呼び出しは、現在のコントラクトの関数を内部で呼び出す場合と同様に、そのエントリーラベルにジャンプすることで実現します。

外部関数は、アドレスと関数シグネチャで構成されており、外部関数呼び出しを介して渡したり、外部関数呼び出しから返したりできます。

.. Note that public functions of the current contract can be used both as an internal and as an external function.
.. To use ``f`` as an internal function, just use ``f``, if you want to use its external form, use ``this.f``.

現在のコントラクトの public 関数は、内部関数としても外部関数としても使用できることに注意してください。  
``f`` を内部関数として使いたい場合はそのまま ``f`` を使用し、外部形式で使いたい場合は ``this.f`` を使います。

.. If a function type variable is not initialised, calling it results in a :ref:`Panic error<assert-and-require>`.
.. The same happens if you call a function after using ``delete`` on it.

関数型の変数が初期化されていない状態で呼び出すと、:ref:`Panic エラー <assert-and-require>` が発生します。  
同様に、``delete`` を使用して関数を削除した後に呼び出した場合も同じエラーが発生します。

.. note::
   ラムダ関数やインライン関数は将来的に対応が予定されていますが、現在はまだサポートされていません。

.. Declaration syntax

宣言構文
^^^^^^^^

関数型は以下のように表記されます。

.. code-block:: solidity
    :force:

    function (<parameter types>) {internal|external} [pure|view|payable] [returns (<return types>)]

パラメータ型とは対照的に、リターン型は空にできません。
関数型が何も返さない場合は、 ``returns (<return types>)`` の部分をすべて省略しなければなりません。

デフォルトでは、関数型は内部的なものなので、 ``internal`` キーワードは省略できます。
これは関数型にのみ適用されることに注意してください。
コントラクトで定義された関数については、ビジビリティを明示的に指定する必要があり、デフォルトはありません。

変換
^^^^

関数型 ``A`` は、それらのパラメータ型が同一であり、戻り値の型が同一であり、それらの内部/外部プロパティが同一であり、 ``A`` の状態の変更可能性が ``B`` の状態の変更可能性よりも制限されている場合に限り、関数型 ``B`` に暗黙的に変換可能です。
具体的には以下です。

-  ``pure`` 関数を ``view`` 、 ``non-payable`` 関数に変換可能
-  ``view`` 関数から ``non-payable`` 関数への変換が可能
-  ``payable`` 関数から ``non-payable`` 関数への変換が可能

これら以外の関数型間の変換はできません。

.. To clarify, rejecting ether is more restrictive than not rejecting ether.
.. This means you can override a payable function with a non-payable but not the other way around.

``payable`` と ``non-payable`` のルールは少しわかりにくいかもしれませんが、要するにある関数が ``payable`` であれば、ゼロのEtherの支払いも受け入れるということなので、 ``non-payable`` でもあるということです。
一方で、 ``non-payable`` 関数は送られてきたEtherを拒否するので、 ``non-payable`` 関数を ``payable`` 関数に変換することはできません。
明確にするために、etherを拒否することは、etherを拒否しないことよりも制限されます。
つまり、payableな関数をnon-payableな関数で上書きすることは可能ですが、その逆はできません。

.. Additionally, When you define a ``non-payable`` function pointer, the compiler does not enforce that the pointed function will actually reject ether.
.. Instead, it enforces that the function pointer is never used to send ether.
.. Which makes it possible to assign a ``payable`` function pointer to a ``non-payable`` function pointer ensuring both types behave the same way, i.e, both cannot be used to send ether.

さらに、 ``non-payable`` な関数ポインタを定義した場合、コンパイラは指定した関数が実際にEtherを拒否することを強制するわけではありません。
その代わりに、その関数ポインタは決して ether を送るために使われないことを強制します。
そのため、 ``payable`` な関数ポインタを ``non-payable`` な関数ポインタに割り当てることで、両方の型が同じように動作する、つまり、どちらもEtherを送信するために使用できないことを保証することが可能になります。

外部関数型がSolidityのコンテキスト外で使用される場合は、 ``function`` 型として扱われ、アドレスに続いて関数識別子をまとめて1つの ``bytes24`` 型にエンコードします。

内部型の関数は、どこで定義されているかに関わらず、内部関数型の変数に代入できます。
これには、コントラクトとライブラリの両方のプライベート関数、内部関数、パブリック関数のほか、フリーの関数も含まれます。
一方、外部関数型は、パブリック関数と外部コントラクト関数にのみ対応しています。

.. note::
    .. External functions with ``calldata`` parameters are incompatible with external function types with ``calldata`` parameters.
    .. They are compatible with the corresponding types with ``memory`` parameters instead.
    .. For example, there is no function that can be pointed at by a value of type ``function (string calldata) external`` while ``function (string memory) external`` can point at both ``function f(string memory) external {}`` and ``function g(string calldata) external {}``.
    .. This is because for both locations the arguments are passed to the function in the same way.
    .. The caller cannot pass its calldata directly to an external function and always ABI-encodes the arguments into memory.
    .. Marking the parameters as ``calldata`` only affects the implementation of the external function and is meaningless in a function pointer on the caller's side.

    ``calldata`` パラメータを持つ外部関数は、 ``calldata`` パラメータを持つ外部関数型と互換性がありません。
    代わりに ``memory`` パラメータを持つ対応する型と互換性があります。
    例えば、 ``function (string calldata) external`` 型の値が指すことのできる関数はありませんが、 ``function (string memory) external`` は ``function f(string memory) external {}`` と ``function g(string calldata) external {}`` を指すことができます。
    これは、どちらの場所でも、引数が同じように関数に渡されるからです。
    呼び出し元はcalldataを直接外部関数に渡すことはできず、常に引数をメモリにABIエンコードします。
    パラメータを ``calldata`` としてマークすることは、外部関数の実装にのみ影響し、呼び出し側の関数ポインタでは意味を持ちません。

.. TODO:

<<<<<<< HEAD
.. warning::
    .. Comparison of internal function pointers can have unexpected results in the legacy pipeline with the optimizer enabled, as it can collapse identical functions into one, which will then lead to said function pointers comparing as equal instead of not.
    .. Such comparisons are not advised, and will lead to the compiler issuing a warning, until the next breaking release (0.9.0), when the warning will be upgraded to an error, thereby making such comparisons disallowed.
=======
.. note::
    Since Solidity 0.9.0, internal function pointers can no longer be compared.
>>>>>>> english/develop

    最適化が有効な従来のパイプラインでは、内部関数ポインタの比較が予期しない結果をもたらすことがあります。  
    これは、同一の関数が最適化によって統合されてしまい、本来は異なるはずの関数ポインタが等しいと評価される可能性があるためです。

    このような比較は推奨されておらず、現在はコンパイラによって警告が出されます。  
    次の後方互換性を破るリリース（0.9.0）ではこの警告はエラーに格上げされ、  
    このような比較は許可されなくなります。

ライブラリは、 ``delegatecall`` と :ref:`セレクタへの異なるABI規約 <library-selectors>` の使用を必要とするため、除外されます。
インターフェースで宣言された関数は定義を持たないので、それを指し示すことも意味がありません。

メンバー
^^^^^^^^

外部（またはパブリック）関数には、次のようなメンバーを持ちます。

* ``.address`` は、関数のコントラクトのアドレスを返します。

* ``.selector`` が :ref:`ABI関数セレクタ<abi_function_selector>` を返します。

.. note::

    外部（またはパブリック）関数には、追加のメンバー ``.gas(uint)`` と ``.value(uint)`` がありました。
    これらはSolidity 0.6.2で非推奨となり、Solidity 0.7.0で削除されました。
    代わりに ``{gas: ...}`` と ``{value: ...}`` を使って、それぞれ関数に送られるガスの量やweiの量を指定してください。
    詳細は :ref:`外部関数呼び出し<external-function-calls>` を参照してください。

.. Value stability across contract updates

.. _function-type-value-stability-across-contract-updates:

コントラクトの更新における値の安定性
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. An important aspect to consider when using values of function types is whether the value will remain valid if the underlying code changes.

関数型の値を使用する際に重要な点は、その値が基盤となるコードの変更後も有効であり続けるかどうかです。

.. The state of the blockchain is not completely immutable and there are multiple ways to place different code under the same address:

ブロックチェーンの状態は完全に不変というわけではなく、同じアドレスの下に異なるコードを配置する方法が複数存在します:

.. - Directly deploying different code using :ref:`salted contract creation<salted-contract-creations>`.
.. - Delegating to a different contract via :ref:`DELEGATECALL<delegatecall>`
..   (upgradeable code behind a proxy contract is a common example of this).
.. - Account abstraction as defined by `EIP-7702 <https://eips.ethereum.org/EIPS/eip-7702>`_.

<<<<<<< HEAD
- :ref:`ソルト付きコントラクト生成 <salted-contract-creations>` を使って、異なるコードを直接デプロイ。
- :ref:`DELEGATECALL <delegatecall>` を通じて別のコントラクトへ委譲
  （プロキシコントラクトの背後にあるアップグレード可能なコードがその代表的な例）。
- `EIP-7702 <https://eips.ethereum.org/EIPS/eip-7702>`_ に定義されるアカウント抽象化。

.. External function types can be considered as stable as contract's ABI, which makes them very portable.
.. Their ABI representation always consists of a contract address and a function selector and it is perfectly safe to store them long-term or pass them between contracts.
.. While it is possible for the referenced function to change or disappear, a direct external call would be affected the same way, so there is no additional risk in such use.

外部関数型はコントラクトの ABI と同じくらい安定していると考えることができるため、非常に移植性が高いです。
その ABI 表現は常にコントラクトアドレスと関数セレクタで構成されており、長期間の保存やコントラクト間での受け渡しにおいても安全です。
参照している関数が変更されたり消失したりする可能性はありますが、それは直接の外部呼び出しでも同様に影響を受けるため、
そのような使い方に追加的なリスクはありません。

.. In case of internal functions, however, the value is an identifier that is strongly tied to contract's bytecode.
.. The actual representation of the identifier is an implementation detail and may change between compiler versions or even :ref:`between different backends<internal-function-pointers-in-ir>`.
.. Values assigned under a given representation are deterministic (i.e. guaranteed to remain the same as long as the source code is the same) but are easily affected by changes such as adding, removing or reordering of functions.
.. The compiler is also free to remove internal functions that are never used, which may affect other identifiers.
.. Some representations, e.g. one where identifiers are simply jump targets, may be affected by virtually any change, even one completely unrelated to internal functions.

一方で、内部関数の場合、その値はコントラクトのバイトコードに強く結びついた識別子です。
この識別子の実際の表現は実装依存であり、コンパイラのバージョンや :ref:`異なるバックエンド <internal-function-pointers-in-ir>` 間で変更される可能性があります。
特定の表現のもとで代入される値は決定的（すなわち、ソースコードが同じであれば常に同じ値になることが保証される）ではありますが、
関数の追加・削除・順序の変更といった変化により簡単に影響を受けます。
コンパイラは未使用の内部関数を削除することもあるため、それによって他の識別子に影響が出ることもあります。
識別子が単なるジャンプ先であるような表現では、内部関数とは無関係な変更でさえ影響を与える可能性があります。

.. To counter this, the language limits the use of internal function types outside of the context in which they are valid.
.. This is why internal function types cannot be used as parameters of external functions (or in any other way that is exposed in contract's ABI).
.. However, there are still situations where it is up to the user to decide whether their use is safe or not.
.. For example long-term storage of such values in state variables is discouraged, but may be safe if the contract code is never going to be updated.
.. It is also always possible to side-step any safeguards by using inline assembly.
.. Such use always needs careful consideration.

この問題に対処するため、言語仕様では内部関数型の使用を、それが有効なコンテキストの外では制限しています。
そのため、内部関数型は外部関数の引数として使用することはできません（あるいはコントラクトの ABI に露出するようなその他の方法でも使用できません）。
しかし、それでもその使用が安全かどうかをユーザー自身が判断しなければならない場面は存在します。
例えば、こうした値を状態変数に長期保存することは推奨されませんが、コントラクトのコードが決して更新されないのであれば、安全である可能性もあります。
また、インラインアセンブリを使えば、あらゆる保護機構を回避することも可能です。
このような使い方をする場合には、常に慎重な検討が必要です。
=======
To counter this, the language limits the use of internal function types outside of the context in
which they are valid.
This is why internal function types cannot be used as parameters of external functions (or in any
other way that is exposed in contract's ABI).
For the same reason they cannot be stored in ``calldata``, which only holds ABI-encoded data,
not even when nested in structs or arrays.
However, there are still situations where it is up to the user to decide whether their use is safe or not.
For example long-term storage of such values in state variables is discouraged, but may be safe if
the contract code is never going to be updated.
It is also always possible to side-step any safeguards by using inline assembly.
Such use always needs careful consideration.
>>>>>>> english/develop

.. note::
    .. The removal of unused internal functions only takes into account explicit references to such functions by name.
    .. Implicit references, such as assigning a new value to a function type variable in inline assembly may still lead to the removal of the function if it is not also referenced explicitly elsewhere in the source.

    未使用の内部関数の削除は、関数名による明示的な参照のみを対象としています。
    インラインアセンブリ内で関数型の変数に新しい値を代入するような暗黙的な参照は、
    ソース内の他の場所でその関数が明示的に参照されていない限り、関数の削除を引き起こす可能性があります。


例
^^

メンバーの使い方を示す例:

.. code-block:: solidity

    // SPDX-License-Identifier: GPL-3.0
    pragma solidity >=0.6.4 <0.10.0;

    contract Example {
        function f() public payable returns (bytes4) {
            assert(this.f.address == address(this));
            return this.f.selector;
        }

        function g() public {
            this.f{gas: 10, value: 800}();
        }
    }

内部関数型の使用法を示す例:

.. code-block:: solidity

    // SPDX-License-Identifier: GPL-3.0
    pragma solidity >=0.4.16 <0.10.0;

    library ArrayUtils {
        // 内部関数は、同じコードコンテキストの一部となるため、内部ライブラリ関数で使用できる
        function map(uint[] memory self, function (uint) pure returns (uint) f)
            internal
            pure
            returns (uint[] memory r)
        {
            r = new uint[](self.length);
            for (uint i = 0; i < self.length; i++) {
                r[i] = f(self[i]);
            }
        }

        function reduce(
            uint[] memory self,
            function (uint, uint) pure returns (uint) f
        )
            internal
            pure
            returns (uint r)
        {
            r = self[0];
            for (uint i = 1; i < self.length; i++) {
                r = f(r, self[i]);
            }
        }

        function range(uint length) internal pure returns (uint[] memory r) {
            r = new uint[](length);
            for (uint i = 0; i < r.length; i++) {
                r[i] = i;
            }
        }
    }

    contract Pyramid {
        using ArrayUtils for *;

        function pyramid(uint l) public pure returns (uint) {
            return ArrayUtils.range(l).map(square).reduce(sum);
        }

        function square(uint x) internal pure returns (uint) {
            return x * x;
        }

        function sum(uint x, uint y) internal pure returns (uint) {
            return x + y;
        }
    }

外部関数型を使用するもう一つの例:

.. code-block:: solidity

    // SPDX-License-Identifier: GPL-3.0
    pragma solidity >=0.4.22 <0.10.0;

    contract Oracle {
        struct Request {
            bytes data;
            function(uint) external callback;
        }

        Request[] private requests;
        event NewRequest(uint);

        function query(bytes memory data, function(uint) external callback) public {
            requests.push(Request(data, callback));
            emit NewRequest(requests.length - 1);
        }

        function reply(uint requestID, uint response) public {
            // Here goes the check that the reply comes from a trusted source
            requests[requestID].callback(response);
        }
    }

    contract OracleUser {
        Oracle constant private ORACLE_CONST = Oracle(address(0x00000000219ab540356cBB839Cbe05303d7705Fa)); // known contract
        uint private exchangeRate;

        function buySomething() public {
            ORACLE_CONST.query("USD", this.oracleResponse);
        }

        function oracleResponse(uint response) public {
            require(
                msg.sender == address(ORACLE_CONST),
                "Only oracle can call this."
            );
            exchangeRate = response;
        }
    }
