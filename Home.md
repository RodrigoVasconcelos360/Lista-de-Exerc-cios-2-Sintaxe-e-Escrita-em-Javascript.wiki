function contarOcorrencias(array) {
    const frequencias = {};

    array.forEach(num => {
        frequencias[num] = (frequencias[num] || 0) + 1;
    });

    return frequencias;
}